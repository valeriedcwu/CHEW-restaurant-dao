# 🍽️ CHEW — On-Chain Restaurant DAO

A proof-of-concept decentralized autonomous organization (DAO) that puts a restaurant's **profit rights, financial operations, and governance decisions** entirely on-chain.

Built as a course project for *Blockchain & Cryptocurrency, NYU Tandon (Fall 2025)*.  
Deployed and tested on the **Sepolia testnet**.

> **Team:** Smart contract architecture & front-end integration by myself and one teammate; tokenomics & whitepaper by the third member.

---

## The Idea

Traditional restaurants are opaque to outside investors. Revenue lives in a POS system, costs in Excel, salaries somewhere else — and dividends get decided by management in a black box. 

CHEW maps the restaurant's business logic into a set of verifiable smart contracts:

- Every payment in and out leaves an on-chain record
- Dividend rules are fixed in code, not decided by management
- Major financial decisions require a token holder vote to execute
- Menu preferences are collected through a separate, lightweight voting layer

---

## System Architecture

Six contracts work together as one system:

```
[Investor] ──mUSDT──▶ [Crowdsale] ──mint──▶ [CHEWToken_v2]
                           │                       │
                     ICO capital              voting power +
                           │                  dividend rights
                           ▼                       │
                  [RestaurantAccounts_v2] ◀─────────
                     │    │    │
               Revenue  Expenses  Reserve
                           │
                    [GovernanceProposal] ── passed vote ──▶ executes on RestaurantAccounts
                    [MenuVoting]         ── season result ──▶ off-chain menu reference
```

### Contract Roles

| Contract | Role |
|---|---|
| `musdt.sol` | Mock stablecoin (6 decimals), simulates real USDT for testnet |
| `CHEWToken_v2.sol` | ERC20Votes governance token; also handles dividend accounting |
| `RestaurantAccounts_v2.sol` | On-chain treasury: three-account system (Receiving → Operating + Reserve) |
| `Crowdsale.sol` | ICO module; mints CHEW for mUSDT, funds the Reserve on sale end |
| `GovernanceProposal.sol` | DAO governance: snapshot voting, 60% threshold, on-chain execution |
| `MenuVoting.sol` | Quarterly menu voting; community-facing, no treasury access |

---

## Technical Highlights

### 🔒 Flash-Loan-Resistant Voting
Both governance and menu voting use **snapshot blocks** — voting weight is locked to your CHEW balance at the block when the proposal or season was created. Buying tokens after a proposal is live gives you no additional influence.

### 🏦 Three-Account Treasury Model
`RestaurantAccounts` splits every monthly revenue settlement across three buckets:

```
Monthly Revenue
    └─▶ Receiving Account  (raw inflow)
            └─▶ monthlySettlement()
                    ├─▶ Operating Account  (rent, salaries, utilities — paid immediately)
                    └─▶ Reserve Account    (profit pool → source of annual dividends)
```

If revenue is too low to cover fixed costs, the contract automatically pulls from Reserve to cover the gap — operations come before dividends.

### 📊 Dividend Accounting Without Snapshots
The CHEW token uses a **points-per-token accumulator** pattern (similar to EIP-2222) to track each holder's claimable dividends continuously, without needing to iterate over all holders at distribution time. The math:

```
pointsPerToken += (distributedAmount × SCALE) / totalSupply
claimable[user]  = (balance × pointsPerToken + correction[user]) / SCALE
```

Correction values are updated on every transfer, so dividends always reflect actual holdings regardless of when tokens move.

### 🗳️ Governance Execution is On-Chain
A passed proposal doesn't just update a status flag on a website. The `executeProposal()` function directly calls controlled functions on `RestaurantAccounts` — changing operating parameters or moving funds — with no human intermediary needed.

---

## Fund Flow

**ICO (startup capital):**
```
Investor → buyTokens() → Crowdsale holds mUSDT
Owner calls endSale() → Crowdsale → fundReserveWithICOCapital() → Reserve Account
```

**Daily operations:**
```
Customer → receivePayment() → Receiving Account
Manager → monthlySettlement() → splits to Operating + Reserve
Governance vote → executeApprovedExpense() → Operating Account → Vendor/Supplier
```

**Annual dividends:**
```
Dec 31 snapshot of all CHEW balances
Jan 1  → distributeDividends() → mUSDT sent proportionally to all holders
Unclaimed dividends stay in contract indefinitely — holders can claim any time
```

---

## Interactive Demo

A single-file React app (`interactive_demo.html`) connects all six contracts through MetaMask.

**Tabs:**
- **Dashboard** — CHEW balance, voting power, pending & claimed dividends
- **ICO / Purchase** — buy CHEW with mUSDT
- **Customer Payment** — simulate a restaurant payment hitting the Receiving Account
- **Treasury** — view three-account balances, run monthly settlement, distribute dividends
- **Menu Voting** — submit dishes, vote for your favorites, see live vote tallies
- **Governance** — view active proposals, vote For / Against

To run locally:
```bash
# Serve the file (required — browser security blocks direct file:// access)
npx serve .

# Then open: http://localhost:3000/interactive_demo.html
```

You'll need MetaMask set to **Sepolia testnet** and some SepoliaETH for gas.  
The contracts are already deployed — addresses are hardcoded in the HTML.

---

## Tokenomics Summary

| Parameter | Value |
|---|---|
| Total Supply | Fixed at deployment, no further minting after ICO |
| Community / Investors | 75% via Crowdsale |
| Team Allocation | 25%, 24-month lockup |
| ICO Target | 300,000 mUSDT |
| Dividend Trigger | Year-end only; Reserve must exceed minimum threshold |
| Governance Threshold | 60% For votes to pass |
| Voting Period | 7 days per proposal |
| Menu Season | 90 days per quarter |

---

## Repo Structure

```
├── musdt.sol                   # Mock stablecoin
├── CHEWToken_v2.sol            # Governance token + dividend accounting
├── RestaurantAccounts_v2.sol   # Treasury and accounting
├── Crowdsale.sol               # ICO contract
├── GovernanceProposal.sol      # DAO governance
├── MenuVoting.sol              # Community menu voting
├── interactive_demo.html       # React + Ethers.js frontend
└── whitepaper.pdf              # Full system design and tokenomics
```

---

## Known Limitations

This is a course proof-of-concept, not production-ready. A few honest notes:

- `_getTopDishes()` in MenuVoting uses an O(n²) bubble sort — fine for a demo, would need off-chain computation or a heap for real scale
- `monthlySettlement()` uses `30 days` for month detection, which drifts over real calendar months
- `distributeDividends()` is restricted to a hardcoded December window — a real system would need a more robust trigger
- The demo's `mintDollars` faucet only works if your connected wallet is the mUSDT deployer

---

*Built with Solidity ^0.8.24, OpenZeppelin v5, React 18, Ethers.js v5.*
