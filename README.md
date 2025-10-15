# 🟧 SatoshiVault Protocol

**Unlock Bitcoin’s dormant value through decentralized collateralized lending.**
Borrow against your BTC without selling — maintain sovereignty, liquidity, and long-term upside.

---

## 🧭 Overview

**SatoshiVault** is a **Bitcoin-backed lending protocol** built on **Stacks**, enabling BTC holders to access instant liquidity without relinquishing ownership. Through **trustless overcollateralization** and **on-chain liquidation mechanics**, the protocol ensures financial autonomy while preserving capital efficiency.

Key benefits:

* **Non-custodial BTC loans** with full asset sovereignty
* **Dynamic collateral ratio & liquidation thresholds**
* **On-chain oracle price feeds** for fair-market valuations
* **Smart liquidation safety** to protect both lenders and borrowers

---

## ⚙️ System Overview

At its core, **SatoshiVault** operates as a decentralized **collateralized debt engine**:

1. **Deposit BTC** as collateral (bridged via sBTC or native Stacks-wrapped BTC).
2. **Request a stablecoin loan** at protocol-defined rates.
3. **Monitor collateral health** against real-time BTC price feeds.
4. **Repay loan** to reclaim your full collateral or face liquidation if undercollateralized.

This creates a **self-balancing, trust-minimized lending ecosystem** fully enforced by smart contracts.

---

## 🧩 Contract Architecture

| Component                  | Type      | Description                                                                                         |
| -------------------------- | --------- | --------------------------------------------------------------------------------------------------- |
| **Platform Configuration** | Data Vars | Stores initialization state, system parameters (collateral ratio, fee rate, liquidation threshold). |
| **Loan Registry**          | Map       | Tracks every active loan with borrower details, collateral, loan value, and status.                 |
| **User Index**             | Map       | Maintains a per-user list of active loan IDs for fast lookup.                                       |
| **Collateral Price Feeds** | Map       | Oracle-sourced BTC and asset prices for accurate loan valuation.                                    |
| **Access Control**         | Constant  | Ensures only the contract owner can perform administrative updates (e.g., oracle price or ratios).  |

---

### Contract Constants

| Constant         | Purpose                                                            |
| ---------------- | ------------------------------------------------------------------ |
| `CONTRACT-OWNER` | Defines administrative control for configuration updates.          |
| `VALID-ASSETS`   | Whitelisted assets accepted as collateral (BTC, STX).              |
| `ERR-*` Codes    | Granular error definitions for predictable behavior and debugging. |

---

## 🏗️ Core Functional Modules

### 1. **Platform Management**

Administrative layer for bootstrapping and configuration.

* `initialize-platform` — one-time setup by owner.
* `update-collateral-ratio` / `update-liquidation-threshold` — modify protocol safety margins.
* `update-price-feed` — refresh oracle-sourced BTC price data.

### 2. **Collateral Operations**

Handles user collateral management and accounting.

* `deposit-collateral` — lock BTC as overcollateralized security.
* `get-platform-stats` — aggregate view of system metrics.

### 3. **Loan Lifecycle**

Core mechanics for loan issuance, repayment, and liquidation.

* `request-loan` — mint new loan position against locked BTC.
* `repay-loan` — settle principal + interest, reclaim collateral.
* `check-liquidation` (private) — evaluate collateral ratio; auto-liquidate if below threshold.

### 4. **Oracle & Validation Utilities**

Private helpers enforcing on-chain financial safety:

* `calculate-collateral-ratio`
* `calculate-interest`
* `validate-loan-id`
* `is-valid-asset`, `is-valid-price`

---

## 🔁 Data Flow Summary

```mermaid
flowchart TD
    A[User Deposits BTC Collateral] --> B[Collateral Stored in Contract]
    B --> C[Oracle Updates BTC Price Feed]
    C --> D[User Requests Loan]
    D --> E[Collateral Ratio Calculated]
    E --> F{Above Minimum Ratio?}
    F -->|Yes| G[Loan Created → Loan Registry]
    F -->|No| H[Reject → ERR-INSUFFICIENT-COLLATERAL]
    G --> I[Borrower Receives Stablecoin]
    I --> J[Periodic Ratio Check]
    J --> K{Below Liquidation Threshold?}
    K -->|Yes| L[Trigger Liquidation]
    K -->|No| M[Loan Remains Active]
    L --> N[Collateral Released to Protocol Reserve]
    M --> O[Repayment → Collateral Returned]
```

---

## 🔒 Security Considerations

* **Overcollateralization enforced** via on-chain ratio validation.
* **Oracle verification** ensures price authenticity for fair loan value.
* **Immutable error handling** improves protocol predictability.
* **Administrative gating** via `CONTRACT-OWNER` ensures safe updates.
* **Liquidation safeguards** prevent systemic bad debt accumulation.

---

## 📊 Protocol Parameters

| Parameter                | Default | Description                                          |
| ------------------------ | ------- | ---------------------------------------------------- |
| Minimum Collateral Ratio | `150%`  | Required BTC value relative to loan amount.          |
| Liquidation Threshold    | `120%`  | Position auto-liquidation level.                     |
| Platform Fee Rate        | `1%`    | Protocol-level fee on repayments.                    |
| Interest Rate            | `5%`    | Applied on borrowed principal (block-based accrual). |

---

## 🧪 Read-Only Functions

| Function             | Returns          | Purpose                                       |
| -------------------- | ---------------- | --------------------------------------------- |
| `get-loan-details`   | Loan object      | Fetch full details of a specific loan.        |
| `get-user-loans`     | List of loan IDs | Retrieve active loans for a given user.       |
| `get-platform-stats` | Struct           | View system metrics and total activity.       |
| `get-valid-assets`   | List             | Return currently supported collateral assets. |

---

## 📘 Developer Notes

* Written in **Clarity v2** for predictability and transparency.
* Fully deterministic — no hidden logic, randomness, or external dependencies.
* All critical parameters adjustable only by the platform owner (DAO-ready extension possible).
* Can integrate seamlessly with **sBTC bridge** or **wrapped BTC token standards** for collateral inflow.

---

## 🚀 Future Extensions

* DAO-governed collateral management
* Dynamic interest rate adjustment based on utilization
* Multi-asset collateral pools (ETH, USDC on sBTC)
* Automated liquidation auctions for collateral recovery

---

## 🧑‍💻 Author

**Rejoice Emeka** (@rejoice-x)
*Senior Stacks Smart Contract Developer*
Building secure, composable, and Bitcoin-aligned DeFi primitives.
