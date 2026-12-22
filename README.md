# Mardel Holdings — AI Systems Operator & Blockchain Engineer

Two lanes, one standard: real, working, tested code — public for anyone to judge.

**In crypto since 2017. Building with AI daily since 2023.**
Computer Science studies, Coppin State University. Prompt Engineering certificate, Vanderbilt (Nov 2024).

## Flagship — Sovereign Agent Stack

### [Sovereign Agent Stack](https://github.com/mardelholdings-lab/sovereign-agent-stack)
An AI agent operating system wired to a guardrailed on-chain agent wallet:
the model proposes, a policy gate disposes — **AUTO** for free, internal,
reversible work; **APPROVAL** for spend, public, or credential actions, which
pause for a human tap; **DENY** for banned actions, which never execute.
The same rules are enforced again in the Solidity wallet contract, so the
agent cannot beat the rails even if the software layer is bypassed.
**59/59 tests passing**, with a recorded end-to-end demo run. Local Ganache
prototype — unaudited, no mainnet deployment, no real funds.

## AI / ML — the operator lane

I don't study AI from the sidelines — I run a multi-agent AI operation every day:
a bench of AI agents that builds, publishes, and operates real businesses under
my direction, including an AI front-desk business (AI receptionist / front-office
automation for local companies). These two repos are the engineering underneath
that operation, built the way production AI actually gets judged — by evals.

### [AI Agent Eval Harness](https://github.com/mardelholdings-lab/ai-agent-eval-harness)
A hand-rolled, tool-using AI agent (calculator, knowledge lookup, sandboxed file
read) with full trace logging — and the part almost nobody shows: **an eval
harness that scores it.** 13-task dataset graded on task success, tool-call
correctness (F1), steps used, and cost proxy. **46/46 pytest tests passing**;
baseline eval run: **13/13 tasks passed, tool-call F1 1.000, 1.23 mean steps.**
Python stdlib only — no LangChain — with a deterministic offline model adapter
for tests and an optional real-LLM adapter behind an env var.

### [Production RAG System](https://github.com/mardelholdings-lab/production-rag-system)
A complete retrieval-augmented generation pipeline: ingestion, chunking,
embeddings, a SQLite vector store, ranked retrieval, and cited answers — plus a
**retrieval eval** (16 questions) reporting hit-rate and MRR. **23/23 pytest
tests passing**; eval on the bundled corpus: **hit-rate@1/@3/@5 = 1.000,
MRR = 1.000** (small, distinct corpus — the README says plainly what that does
and doesn't prove). Runs fully offline with a local TF-IDF embedder; optional
OpenAI embeddings/LLM adapters included.

**AI portfolio: 2 repos, 69/69 Python tests passing, every number above from a real run.**

## Blockchain engineering

Solidity smart contract builder focused on EVM contracts that move real money safely:
escrow, royalty / revenue splits, and token systems.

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

Combined Web3 portfolio: 6 production-style contracts, **47/47 tests passing** across both packs.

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

**Web3 portfolio total: 4 public repos, 65/65 tests passing.**

## Skills in progress / in use
AI agents · LLM evals · RAG systems · Python · Prompt engineering ·
Solidity · EVM · ERC-20 / BEP-20 · Foundry / Remix · Smart contract testing ·
Security fundamentals (access control, reentrancy, checks-effects-interactions) ·
Rust / Move — next lanes on a 90-day build plan

## Available for
Remote Applied AI / Forward Deployed AI and Solidity / blockchain engineering
work, plus paid contract tasks — building agents and RAG systems, evals,
contracts, testing, and audit-assist work. The portfolio is the interview:
review the code, then we talk scope and terms.

*Templates in this account are not audited production contracts. Real client funds
at scale require an independent audit, multisig, and timelock — that standard is
stated in every repo, and it's how the work is done.*
