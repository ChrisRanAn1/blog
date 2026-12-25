---
title: "A 60k bite for AI hacker"
date: 2026-12-24 10:00:00 +0800
---

While scanning small Solana protocols I found an obvious critical bug: anyone can take over another depositor's position and withdraw the whole vault with a single deposit. I went to check the on-chain state and look for the team's contact to report it.

## The bug

Bower (`5ZfN6LSr6zp54uBRnjbK83jwyeNrts2AwhfnBobruXyt`) is a wSOL restaking vault: deposits are forwarded into a Kamino Lend reserve, the vault receives kTokens, and each user's claim lives in a `Position` PDA derived from `[b"position", vault, owner]`.

The `Deposit` accounts struct accepts a `position_owner` that is only used for PDA derivation:

```rust
/// The position receiving the funds. Its original identity may differ
/// from the depositor when funding an existing position.
#[account(init_if_needed, payer = user, space = 8 + Position::INIT_SPACE,
          seeds = [b"position", vault.key().as_ref(), position_owner.key().as_ref()], bump)]
pub position: Account<'info, Position>,
/// CHECK: original position identity used only for PDA derivation.
pub position_owner: UncheckedAccount<'info>,
```

It is not a signer and is never checked against `user`. After the deposit, the handler calls:

```rust
pub fn sync_controller(&mut self, depositor: Pubkey, minted: u64) {
    // The pre-deposit share count is what gets compared.
    if self.shares < minted {
        self.owner = depositor;
    }
}
```

`shares` is the pre-deposit balance; `minted` is what the new deposit just minted. Deposit into someone else's position with an amount that mints more shares than they hold, and `owner` becomes you. Wait `WITHDRAW_DELAY_SLOTS` (5 slots), call `withdraw`, done. The comment above `sync_controller` shows where it came from: a fix for a pre-init issue ("a position PDA can be pre-created with a zeroed owner") that introduced a takeover.

The vault was paused (`paused = 1`), but the pause only rejects share-less positions:

```rust
require!(!ctx.accounts.vault.paused || ctx.accounts.position.shares > 0, Paused);
```

The victim position has shares, so the exploit path was the *only* open deposit path.

## How the drain works

In an attacker's shoes, end to end:

1. Pick the target Position. The vault has one: `EYWK5…`, `owner = 9joe…`, `shares = 931,833,099,208` kTokens — the entire vault. No account data is private; the position PDA `[b"position", vault, owner]` is derivable by anyone.
2. Call `deposit(amount, 0)` with `user` = attacker (signer), `position_owner` = the victim's pubkey, `position` = the victim's Position PDA, `user_sol` = the attacker's own wSOL account, and the vault's Kamino accounts. `position_owner` never signs, so the victim does not need to be involved in any way.
3. Pick `amount` so the kTokens minted by Kamino exceed `position.shares`. At the reserve's exchange rate (≈1.165 lamports per kToken) that means a deposit of at least **1,085.6 SOL**. The deposit handler then runs `sync_controller(attacker, minted)`: since pre-deposit `shares` < `minted`, `position.owner` flips to the attacker, and `shares` becomes `V + M`.
4. Wait 5 slots. `withdraw(V + M, 0)` passes: `shares <= position.shares`, `withdraw_delay_elapsed`, and `position.controller() == attacker`.
5. The vault redeems `V + M` kTokens from the Kamino reserve, pays the attacker wSOL minus the 25 bps withdrawal fee, and records `total_shares = 0`.

Every guard on the path is satisfied for free: the ledger check `vault_ctoken.amount >= total_shares` is exact (931,833,099,208 == 931,833,099,208), the reward stream is off so no reward config account is required, and the pause check only looks at `position.shares > 0`.

The attacker deposits ~1,085.6 SOL and walks away with ~2,165.8 SOL — the victim's ~1,080 SOL, minus the fee, is the profit.

## Something felt off

A critical like this in public code with money in it should have been exploited quickly. It hadn't been. And there was nobody to report it to: no website, no Twitter, no Discord, no audit, and the GitHub org and the only active account were created a day after the deployment. So I looked at the chain.

## Timeline (mainnet, UTC)

| Time | Event |
|---|---|
| Nov 29 11:32 | wallet `9joe…` receives 1,137 SOL via a swap — its first transaction ever |
| Dec 1 13:22–16:25 | vault initialized; `9joe…` starts depositing |
| Dec 1 18:33:55 | program upgraded |
| Dec 1 18:34:41 | authority calls `pause(true)` |
| Dec 1 18:36:31 | `pause(false)` — `9joe…` deposits again at 18:36:41 |
| Dec 1 18:36:54 | `pause(true)`, and it stays paused |
| Dec 1 → Dec 15 | ~30 deposits by `9joe…`, zero withdrawals; position reaches 931.8B shares ≈ 1,085.6 SOL |
| Dec 8 | GitHub repo published; same day a DefiLlama PR is opened |
| Dec 9 19:50 | DefiLlama listing merged (~$66k TVL) |
| Dec 11 | a researcher leaves a comment on the DefiLlama PR asking for a security contact |
| Dec 19 18:08 | `9joe…`'s last transaction |

## What the chain shows

- The program owns exactly **one Vault and one Position**. `total_shares == position.shares == vault_ctoken.amount == 931,833,099,208` (~$66.6k). No other user ever existed.
- `9joe…`'s wallet has 43 transactions in total, all Bower, and never withdrew a lamport.
- The authority (`Fhyo…`) is also the upgrade authority, the vault authority and the initializer. Its only activity is Dec 1.
- To trigger the takeover you must mint more than 931.8B shares: your deposit has to be **≥ 1,085.6 SOL of your own money**.
- You then wait 5 slots (≈2 s) before withdrawing — and the team still holds the program's upgrade authority.

## Conclusion

A $60k bite. The only "victim" is almost certainly the team. The vault has been paused since day one, leaving exactly one instruction path open — the exploit. The entry ticket to steal $66k is $66k of your own. This is a bait for AI hunters.

And the trap can close in one transaction. The same key that controls the vault is also the program's upgrade authority; replacement code can sit pre-uploaded in a buffer account, and the moment a deposit lands a single upgrade swaps the program and makes the withdrawal revert. Whatever watching they have — a balance subscription, a websocket log filter — the 5-slot delay is more than enough time for it.
