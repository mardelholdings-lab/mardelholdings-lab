# Mardel Holdings — Blockchain Engineering

Solidity smart contract builder focused on EVM contracts that move real money safely:
escrow, royalty / revenue splits, and token systems.

**In crypto since 2017. Building with AI daily since 2023.**
Computer Science studies, Coppin State University. Prompt Engineering certificate, Vanderbilt (Nov 2024).

## Featured work

### [Solidity Contract Pack 01](https://github.com/mardelholdings-lab/solidity-contract-pack-01)
Production-style templates in Solidity ^0.8.20 — self-contained, compile-verified, **24/24 tests passing**:

- **DealEscrow** — buyer funds lock in contract, release / refund / dispute with an independent arbiter, reentrancy protection
- **RoyaltySplitter** — fixed-share splits (e.g. 70/20/10) for ETH and ERC-20 income, pull-payment pattern
- **TemplateToken** — capped, burnable ERC-20 / BEP-20, owner mint up to cap only

Deploys unchanged on Ethereum, BNB Smart Chain, Avalanche C-Chain, Base, and Polygon.

### [Solidity Contract Pack 02](https://github.com/mardelholdings-lab/solidity-contract-pack-02)
The senior-pattern pack — **23/23 tests passing**:

- **StakingVault** — Synthetix-style staking, reward-per-token accumulator, owner-funded reward periods
- **TokenVesting** — cliff + linear vesting, revocable with the vested amount frozen for the beneficiary
- **MultiSigWallet** — M-of-N multisig (tested 2-of-3): submit / confirm / revoke / execute

Combined portfolio: 6 production-style contracts, **47/47 tests passing** across both packs.

### [Flash Loan Arbitrage Bot](https://github.com/mardelholdings-lab/flash-loan-arbitrage-bot)
Flash-loan arbitrage end to end — **8/8 tests passing**: borrow the money token,
buy the asset on the cheap DEX, sell on the expensive DEX, repay loan + fee,
keep the spread (test trade: 1,000 borrowed → exactly 95 profit; unprofitable
spreads revert with zero loss). Includes the off-chain searcher bot that scans
prices and only triggers when the spread clears fee + buffer.

### [Flash Loan AI App](https://github.com/mardelholdings-lab/flash-loan-ai-app)
The same strategy rebuilt to be run by an AI agent — **10/10 tests passing** —
with the guardrails enforced on-chain: the agent can trade but can never
withdraw, raise its loan cap, or beat the kill switch; max loan, token
allowlist, and profit floor are contract rules, not agent promises.

**Portfolio total: 4 public repos, 65/65 tests passing.**

## Skills in progress / in use
Solidity · EVM · ERC-20 / BEP-20 · Foundry / Remix · Smart contract testing ·
Security fundamentals (access control, reentrancy, checks-effects-interactions) ·
Rust / Move — next lanes on a 90-day build plan

## Available for
Remote Solidity / blockchain engineering work and paid contract tasks —
building contracts, testing, and audit-assist work.

*Templates in this account are not audited production contracts. Real client funds
at scale require an independent audit, multisig, and timelock — that standard is
stated in every repo, and it's how the work is done.*
