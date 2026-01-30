# Property Classification Taxonomy for Solidity Smart Contracts

## Version 2.0 (FINAL) | Comprehensive Framework for Invariant Testing

**Campaigns Analyzed:** 60 Public Fuzzing Campaigns
**Last Updated:** January 2026

---

## Table of Contents

1. [Overview](#1-overview)
2. [Property Type Classification](#2-property-type-classification)
3. [Property Category Taxonomy](#3-property-category-taxonomy)
4. [Pattern Detection Rules](#4-pattern-detection-rules)
5. [Protocol-Specific Patterns](#5-protocol-specific-patterns)
6. [Naming Conventions](#6-naming-conventions)
7. [Quick Reference Cards](#7-quick-reference-cards)

---

## 1. Overview

This taxonomy provides a systematic classification of properties/invariants for Solidity smart contract testing. It is designed for:

- **Human auditors** - Systematic property discovery
- **AI systems** - Pattern-based property detection
- **Code generation** - Structured property templates

### Source Analysis

| Security Firm | Campaigns | Key Contributions |
|---------------|-----------|-------------------|
| Trail of Bits | 8 | Uniswap V4, Curvance, Primitive Finance |
| Enigma Dark | 6 | Aave v3.3, Euler Vault Kit, EulerSwap |
| Perimeter Security | 5 | Origin Protocol, Drips Network |
| Recon | 10 | Liquity, Centrifuge, Superform |
| Antonio Viggiano | 5 | BadgerDAO eBTC, Size Credit |
| Guardian Audits | 4 | Gamma, Abracadabra |
| Zealynx Security | 4 | Autonolas, BastionWallet, Possum Labs |
| Others | 18 | Various protocols |

---

## 2. Property Type Classification

### 2.1 Verification Scope (When to Check)

| Type | Definition | When Checked | Chimera Pattern |
|------|------------|--------------|-----------------|
| **Invariant (INV)** | Must hold across ALL states | Between every action | `property_xxx()` |
| **Global Postcondition (GPOST)** | Must hold after ANY action | In `__after()` hook | `_checkGlobalPostconditions()` |
| **Handler-Specific Postcondition (HSPOST)** | Must hold after SPECIFIC actions | End of handler | Inside `handler_xxx()` |
| **Precondition (PRE)** | Must be true BEFORE action | Before action | `require()` or early return |

### 2.2 Assertion Strength (How to Check)

| Type | Definition | Solidity Pattern | When to Use |
|------|------------|------------------|-------------|
| **Exact Equality** | Values must be exactly equal | `eq(a, b, "ID")` | Integer counts, IDs |
| **Approximate Equality** | Values equal within tolerance | `assertApproxEqAbs(a, b, tol)` | Fixed-point math |
| **Ordering (≤, ≥, <, >)** | Relational constraints | `gte(a, b, "ID")` | Bounds, monotonicity |
| **Boolean** | True/false conditions | `t(condition, "ID")` | State flags |
| **Non-Revert** | Function must not revert | `try {} catch { t(false, "ID") }` | Liveness |

### 2.3 Decision Tree for Property Type

```
START
  │
  ├─ Does it need to hold ALL the time? ──► YES ──► INVARIANT
  │                                              │
  │                                              └─ Example: totalSupply == sum(balances)
  │
  └─ NO
      │
      ├─ Does it need to hold after EVERY action? ──► YES ──► GPOST
      │                                                    │
      │                                                    └─ Example: indices never decrease
      │
      └─ NO
          │
          ├─ Does it need to hold after SPECIFIC actions? ──► YES ──► HSPOST
          │                                                        │
          │                                                        └─ Example: deposit increases balance
          │
          └─ Does it need to be true BEFORE action? ──► YES ──► PRECONDITION
                                                             │
                                                             └─ Example: user has sufficient balance
```

---

## 3. Property Category Taxonomy

### 3.1 Category Overview

| Code | Category | % | Description | Key Question |
|------|----------|---|-------------|--------------|
| ACC | Accounting | 25% | Sum equality, balance consistency | "Do things add up?" |
| COL | Collateralization | 15% | Health ratios, liquidation | "Is it healthy enough?" |
| STM | State Machine | 12% | Transitions, lifecycle | "Is this transition valid?" |
| BND | Boundary | 12% | Caps, minimums, ranges | "Is it within limits?" |
| DIR | Directional | 10% | Operation effects | "Did it move the right way?" |
| TMP | Temporal | 8% | Time-based restrictions | "Is timing correct?" |
| ERC | ERC Compliance | 8% | Standard conformance | "Does it follow the standard?" |
| ORC | Oracle | 5% | Price feed reliability | "Is external data valid?" |
| ACL | Access Control | 3% | Permissions | "Is this allowed?" |
| OTH | Other | 2% | Protocol-specific | "Protocol-specific rules" |

---

### 3.2 ACC: Accounting Properties (25%)

#### ACC-SUM: Sum Equality
```
Pattern: global_total == Σ(individual_values)
```

| Sub-Type | Pattern | Example | Detection Signal |
|----------|---------|---------|------------------|
| Supply-Balance | `totalSupply == Σ balanceOf` | ERC20 | `totalSupply` + `balanceOf` mapping |
| Debt-User | `totalBorrowed == Σ debtOf` | Lending | `totalBorrowed` + debt mapping |
| Collateral-Position | `totalCollateral == Σ position.coll` | CDP | `totalCollateral` + position struct |
| Stakes-User | `totalStaked == Σ stakeOf` | Staking | `totalStaked` + stake mapping |
| Shares-User | `totalShares == Σ sharesOf` | Vault | `totalShares` + shares mapping |

**Structured Output:**
```json
{
  "category": "ACC",
  "subcategory": "SUM",
  "pattern": "sum_equality",
  "left": "totalSupply",
  "right": "sum(balanceOf[user] for user in actors)",
  "tolerance": "actors.length * 2"
}
```

#### ACC-BAL: Balance Consistency
```
Pattern: actual_balance >= accounting_value
```

| Sub-Type | Pattern | Example | Detection Signal |
|----------|---------|---------|------------------|
| Real vs Virtual | `token.balanceOf(this) >= virtualBalance` | Pools | External balance vs internal |
| Reserve Backing | `reserves >= totalClaims` | Vaults | Reserve variable + claims |
| Solvency | `assets >= liabilities` | Lending | Asset/liability variables |

#### ACC-CON: Conservation
```
Pattern: operation preserves total value
```

| Sub-Type | Pattern | Example |
|----------|---------|---------|
| Transfer | `delta_from + delta_to == 0` | ERC20 |
| Supply | `supply_before == supply_after` (no mint/burn) | Any token |
| Fee | `collected == expected` | Fee-taking protocols |

---

### 3.3 COL: Collateralization Properties (15%)

#### COL-RAT: Collateralization Ratios
```
Pattern: ratio >= minimum_threshold
```

| Sub-Type | Pattern | Example | Detection Signal |
|----------|---------|---------|------------------|
| Individual Health | `ICR >= MCR` | CDP | `getICR()`, `MCR` constant |
| System Health | `TCR >= CCR` | CDP | `getTCR()`, `CCR` constant |
| Health Factor | `HF >= 1.0` | Lending | `healthFactor()` function |
| LTV | `debt/collateral <= maxLTV` | Lending | LTV calculations |

**Structured Output:**
```json
{
  "category": "COL",
  "subcategory": "RAT",
  "pattern": "ratio_threshold",
  "metric": "healthFactor",
  "threshold": "1e18",
  "operator": "gte",
  "condition": "position.hasDebt"
}
```

#### COL-LIQ: Liquidation Rules
```
Pattern: liquidation only when conditions met
```

| Sub-Type | Pattern | Example |
|----------|---------|---------|
| Health-Based | `liquidatable iff HF < 1` | Lending |
| Mode-Dependent | `ICR < MCR (normal) or ICR < CCR (recovery)` | CDP |
| Grace Period | `liquidatable after gracePeriod` | CDP |

---

### 3.4 STM: State Machine Properties (12%)

#### STM-TRN: Valid Transitions
```
Pattern: state only transitions via valid paths
```

| Sub-Type | Pattern | Example | Detection Signal |
|----------|---------|---------|------------------|
| Lifecycle | `PENDING → ACTIVE → CLOSED` | Streaming | enum Status |
| Position | `ACTIVE → LIQUIDATED` | CDP | Status field in struct |
| Governance | `PROPOSED → APPROVED → EXECUTED` | Governance | Proposal state |

**State Machine Definition:**
```
VALID TRANSITIONS:
  PENDING   → [ACTIVE, CANCELED]
  ACTIVE    → [SETTLED, CANCELED]
  SETTLED   → [DEPLETED]
  CANCELED  → []  (terminal)
  DEPLETED  → []  (terminal)
```

#### STM-EXC: State Exclusivity
```
Pattern: entity in exactly one state
```

| Sub-Type | Pattern | Example |
|----------|---------|---------|
| Mutual Exclusion | `isActive XOR isClosed` | Positions |
| Epoch State | `one state per epoch` | Governance |

---

### 3.5 BND: Boundary Properties (12%)

#### BND-CAP: Cap Enforcement
```
Pattern: value <= cap
```

| Sub-Type | Pattern | Example | Detection Signal |
|----------|---------|---------|------------------|
| Supply Cap | `totalSupply <= supplyCap` | Lending | `supplyCap` variable |
| Borrow Cap | `totalBorrowed <= borrowCap` | Lending | `borrowCap` variable |
| User Limit | `userBalance <= maxPerUser` | Vaults | Per-user limits |

#### BND-MIN: Minimum Requirements
```
Pattern: value >= minimum
```

| Sub-Type | Pattern | Example | Detection Signal |
|----------|---------|---------|------------------|
| Min Collateral | `coll >= MIN_COLL` | CDP | `MIN_COLLATERAL` constant |
| Min Debt | `debt >= MIN_DEBT` | CDP/Lending | `MIN_DEBT` constant |
| Dust Prevention | `amount >= dustThreshold` | Any | Dust threshold |

#### BND-RNG: Range Constraints
```
Pattern: MIN <= value <= MAX
```

| Sub-Type | Pattern | Example | Detection Signal |
|----------|---------|---------|------------------|
| Price Bounds | `MIN_PRICE < price < MAX_PRICE` | AMM | Price bounds constants |
| Fee Bounds | `0 <= fee <= MAX_FEE` | Any | Fee percentage limits |
| Tick Bounds | `MIN_TICK <= tick <= MAX_TICK` | Concentrated AMM | Tick math constants |

---

### 3.6 DIR: Directional Properties (10%)

#### DIR-OPS: Operation Direction
```
Pattern: operation moves value in expected direction
```

| Sub-Type | Pattern | Example | Detection Signal |
|----------|---------|---------|------------------|
| Add Collateral | `ICR_after >= ICR_before` | CDP | `addCollateral` function |
| Remove Collateral | `ICR_after <= ICR_before` | CDP | `withdrawCollateral` function |
| Deposit | `balance_after >= balance_before` | Vault | `deposit` function |
| Borrow | `HF_after <= HF_before` | Lending | `borrow` function |
| Swap | `zeroForOne → price decreases` | AMM | Swap direction params |

**Structured Output:**
```json
{
  "category": "DIR",
  "subcategory": "OPS",
  "action": "deposit",
  "metric": "userBalance",
  "direction": "increase",
  "operator": "gte",
  "compare": "before_after"
}
```

#### DIR-DEL: Delta Consistency
```
Pattern: deltas sum correctly
```

| Sub-Type | Pattern | Example |
|----------|---------|---------|
| Balance Delta | `after == before + delta` | Any |
| Currency Delta | `delta0 + delta1 == 0` | DEX |

---

### 3.7 TMP: Temporal Properties (8%)

#### TMP-MON: Monotonicity
```
Pattern: value only moves in one direction over time
```

| Sub-Type | Pattern | Example | Detection Signal |
|----------|---------|---------|------------------|
| Non-Decreasing | `value_after >= value_before` | Interest indices | `liquidityIndex`, `borrowIndex` |
| Non-Increasing | `value_after <= value_before` | Rebasing tokens | `creditsPerToken` |
| Timestamp Order | `lastUpdate <= block.timestamp` | Any | `lastUpdate` variable |

#### TMP-RES: Time Restrictions
```
Pattern: action restricted by time
```

| Sub-Type | Pattern | Example | Detection Signal |
|----------|---------|---------|------------------|
| Once Per Epoch | `lastAction[epoch] == false` | Governance | Epoch-based mappings |
| Cliff | `claimable iff time >= cliff` | Vesting | `cliff` timestamp |
| Delay | `executable iff time >= delay` | Governance | Timelock delay |
| Expiry | `action iff time < expiry` | Options | `expiry` timestamp |

---

### 3.8 ERC: ERC Standard Compliance (8%)

#### ERC-20: Token Standard
```solidity
// Core Properties
transfer(amount) → from.balance -= amount AND to.balance += amount
transferFrom(amount) → respects allowance
approve(spender, amount) → sets allowance
```

#### ERC-4626: Vault Standard
```solidity
// Non-Revert Properties
asset() MUST NOT revert
totalAssets() MUST NOT revert
maxDeposit() MUST NOT revert
maxMint() MUST NOT revert
maxWithdraw() MUST NOT revert
maxRedeem() MUST NOT revert

// Preview Accuracy
previewDeposit(a) <= actual shares minted
previewMint(s) >= actual assets required
previewWithdraw(a) >= actual shares burned
previewRedeem(s) <= actual assets received

// Roundtrip Loss Direction
redeem(deposit(a)) <= a
withdraw(mint(s)) >= s
deposit(redeem(s)) <= s
mint(withdraw(a)) >= a
```

#### ERC-7540: Async Vaults
```solidity
// Async Properties
previewDeposit() MUST revert
previewMint() MUST revert
requestDeposit() → creates pending request
claimDeposit() → fulfills pending request
pendingDepositRequest(owner) → returns unfulfilled amount
```

---

### 3.9 ORC: Oracle Properties (5%)

#### ORC-REL: Reliability
```
Pattern: oracle data is valid and available
```

| Sub-Type | Pattern | Example | Detection Signal |
|----------|---------|---------|------------------|
| Non-Revert | `getPrice() does not revert` | Any oracle | `fetchPrice()` function |
| Freshness | `updatedAt + heartbeat >= now` | Chainlink | Timestamp check |
| Consistency | `price(tx1) == price(tx1)` | Same tx | Price getter |

#### ORC-FLB: Fallback Logic
```
Pattern: graceful degradation
```

| Sub-Type | Pattern | Example |
|----------|---------|---------|
| Primary First | Use primary if working | Multi-oracle |
| Secondary | Use fallback if primary fails | Multi-oracle |
| Last Good | Use cached if all fail | Emergency mode |

---

### 3.10 ACL: Access Control Properties (3%)

#### ACL-ROL: Role-Based Access
```
Pattern: action requires specific role
```

| Sub-Type | Pattern | Example | Detection Signal |
|----------|---------|---------|------------------|
| Owner Only | `onlyOwner` | Admin functions | `onlyOwner` modifier |
| Role-Based | `hasRole(ADMIN_ROLE)` | OpenZeppelin | `hasRole` check |
| Controller | `msg.sender == controller` | Protocol-specific | Controller address |

#### ACL-STA: State-Based Access
```
Pattern: state determines permissions
```

| Sub-Type | Pattern | Example |
|----------|---------|---------|
| Active Only | `status == ACTIVE` to act | Positions |
| Healthy Only | `healthFactor >= 1` to borrow | Lending |
| Not Paused | `!paused` to operate | Emergency |

---

## 4. Pattern Detection Rules

### 4.1 Code Pattern → Property Mapping

| Code Pattern | Suggested Property | Category |
|--------------|-------------------|----------|
| `mapping(address => uint256) balances` + `uint256 totalSupply` | Sum equality | ACC-SUM |
| `token.balanceOf(address(this))` vs internal variable | Balance consistency | ACC-BAL |
| `require(healthFactor >= MIN)` | Health threshold | COL-RAT |
| `uint256 public cap` or `MAX_*` constant | Cap enforcement | BND-CAP |
| `enum Status { ... }` | State machine | STM-TRN |
| `uint256 public lastUpdate` | Timestamp ordering | TMP-MON |
| `onlyOwner` modifier | Access control | ACL-ROL |
| `oracle.getPrice()` | Oracle reliability | ORC-REL |

### 4.2 Function Signature → Property Mapping

| Function Signature | Expected Property | Type |
|--------------------|-------------------|------|
| `deposit(uint256 amount)` | Balance increases | DIR/HSPOST |
| `withdraw(uint256 amount)` | Balance decreases | DIR/HSPOST |
| `borrow(uint256 amount)` | Debt increases, HF decreases | DIR/HSPOST |
| `repay(uint256 amount)` | Debt decreases, HF increases | DIR/HSPOST |
| `transfer(address, uint256)` | Conservation of value | ACC-CON |
| `swap(...)` | Price moves correctly | DIR-OPS |
| `liquidate(...)` | Only if unhealthy | COL-LIQ |
| `addCollateral(...)` | ICR increases | DIR-OPS |

### 4.3 Variable Name → Property Mapping

| Variable Pattern | Suggested Property | Category |
|------------------|-------------------|----------|
| `total*` | Aggregation (sum equality) | ACC-SUM |
| `*Balance` | Balance consistency | ACC-BAL |
| `*Supply` | Supply cap or sum | ACC/BND |
| `*Debt` | Debt accounting | ACC-SUM |
| `*Rate` | Interest/exchange rate | TMP-MON |
| `*Ratio` | Collateralization check | COL-RAT |
| `*Cap`, `*Limit`, `max*` | Boundary constraint | BND-CAP |
| `*Timestamp`, `lastUpdate` | Temporal ordering | TMP-MON |
| `*Status`, `*State` | State machine | STM-TRN |
| `*Index` | Monotonicity | TMP-MON |

### 4.4 Modifier → Property Mapping

| Modifier | Suggested Property | Category |
|----------|-------------------|----------|
| `onlyOwner` | Owner-only access | ACL-ROL |
| `onlyRole(ROLE)` | Role-based access | ACL-ROL |
| `whenNotPaused` | Pause state check | ACL-STA |
| `nonReentrant` | Reentrancy guard | (Security) |

---

## 5. Protocol-Specific Patterns

### 5.1 DEX/AMM Pattern Library

| ID | Property | Pattern | Detection |
|----|----------|---------|-----------|
| DEX-01 | Price direction | `zeroForOne → sqrtPrice decreases` | Swap params |
| DEX-02 | K constant | `x * y = k (±fee)` | Reserve math |
| DEX-03 | Fee collection | `feeGrowth monotonic` | Fee state |
| DEX-04 | Liquidity conservation | `Σ liquidity unchanged by swaps` | Liquidity tracking |
| DEX-05 | Slippage bounds | `amountOut >= minAmountOut` | Slippage params |
| DEX-06 | Tick bounds | `MIN_TICK <= tick <= MAX_TICK` | Tick math |

### 5.2 Lending Protocol Pattern Library

| ID | Property | Pattern | Detection |
|----|----------|---------|-----------|
| LEND-01 | Supply accounting | `totalSupply == Σ aTokenBalance` | aToken mapping |
| LEND-02 | Debt accounting | `totalDebt == Σ debtBalance` | Debt mapping |
| LEND-03 | Solvency | `poolBalance >= virtualBalance` | Token balance |
| LEND-04 | Health enforcement | `HF >= 1 for borrowers` | Health factor |
| LEND-05 | Liquidation trigger | `liquidatable iff HF < 1` | Liquidation |
| LEND-06 | Interest monotonic | `borrowIndex only increases` | Index state |
| LEND-07 | Supply cap | `totalSupply <= supplyCap` | Cap variable |
| LEND-08 | Borrow cap | `totalBorrowed <= borrowCap` | Cap variable |

### 5.3 CDP Protocol Pattern Library

| ID | Property | Pattern | Detection |
|----|----------|---------|-----------|
| CDP-01 | TCR formula | `TCR = Σcoll * price / Σdebt` | TCR function |
| CDP-02 | ICR threshold | `ICR >= MCR (normal mode)` | ICR check |
| CDP-03 | Recovery trigger | `recovery iff TCR < CCR` | Mode check |
| CDP-04 | Sorted list | `list[i].ICR >= list[i+1].ICR` | Sorted structure |
| CDP-05 | TCR improvement | `TCR increases after liquidation` | Liquidation |
| CDP-06 | Min debt | `debt >= MIN_DEBT` | Debt floor |
| CDP-07 | Redemption order | `redeem from lowest ICR` | Redemption |

### 5.4 Vault (ERC4626) Pattern Library

| ID | Property | Pattern | Detection |
|----|----------|---------|-----------|
| VAULT-01 | Non-revert | `asset() doesn't revert` | View function |
| VAULT-02 | Non-revert | `totalAssets() doesn't revert` | View function |
| VAULT-03 | Roundtrip | `redeem(deposit(a)) <= a` | Deposit/redeem |
| VAULT-04 | Preview accuracy | `previewDeposit <= actual` | Preview vs actual |
| VAULT-05 | Share accounting | `totalShares == Σ sharesOf` | Share mapping |
| VAULT-06 | No inflation | `sharePrice cannot be manipulated` | First deposit |

### 5.5 Governance Pattern Library

| ID | Property | Pattern | Detection |
|----|----------|---------|-----------|
| GOV-01 | Vote conservation | `totalVotes == Σ userVotes` | Vote mapping |
| GOV-02 | State transitions | `PROPOSED → APPROVED → EXECUTED` | State enum |
| GOV-03 | Quorum | `votes >= quorum for passage` | Quorum check |
| GOV-04 | Timelock | `execution after delay` | Delay variable |
| GOV-05 | Terminal states | `EXECUTED, CANCELED are final` | State machine |

---

## 6. Naming Conventions

### 6.1 Recommended Format (Chimera Standard)

```
{PROTOCOL}_{MODULE}_{TYPE}_{NUMBER}

Components:
- PROTOCOL: 2-5 letter code (AAVE, UNI, EBTC)
- MODULE: Component name (POOL, VAULT, GOV, ORACLE)
- TYPE: INV (invariant), GPOST, HSPOST, PRE
- NUMBER: Sequential (01, 02, ...)

Examples:
- AAVE_POOL_INV_01
- UNI_SWAP_HSPOST_03
- EBTC_CDP_GPOST_12
```

### 6.2 Function Naming by Tool

| Tool | Format | Example |
|------|--------|---------|
| Echidna | `echidna_propertyName()` | `echidna_supply_equals_balances()` |
| Medusa | `property_propertyName()` | `property_supply_equals_balances()` |
| Foundry | `invariant_propertyName()` | `invariant_supply_equals_balances()` |
| Chimera | `property_propertyName()` | `property_supply_equals_balances()` |

### 6.3 Industry Convention Comparison

| Firm/Project | Pattern | Example |
|--------------|---------|---------|
| Trail of Bits | `{PROJECT}-{ACTION}-{NUM}` | `UNI-SWAP-01` |
| Enigma Dark | `{MODULE}_{TYPE}_{LETTER}` | `BASE_INVARIANT_A` |
| Recon | `property_{description}()` | `property_sum_of_shares()` |
| eBTC | `{MODULE}_{NUM}` | `CDPM_03`, `AP_01` |
| Maple | `assert_{component}_invariant_{letter}` | `assert_ftl_invariant_A` |
| Sablier | `invariant_{Description}` | `invariant_ContractBalance` |

---

## 7. Quick Reference Cards

### 7.1 Property Discovery Flowchart

```
┌─────────────────────────────────────────────────────────────┐
│                  PROPERTY DISCOVERY FLOW                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. IDENTIFY STATE VARIABLES                                │
│     │                                                       │
│     ├── totalSupply, balances → ACC-SUM                    │
│     ├── healthFactor, ICR → COL-RAT                        │
│     ├── enum Status → STM-TRN                              │
│     ├── cap, limit, max → BND-CAP                          │
│     ├── lastUpdate, index → TMP-MON                        │
│     └── oracle, price → ORC-REL                            │
│                                                             │
│  2. IDENTIFY KEY FUNCTIONS                                  │
│     │                                                       │
│     ├── deposit/withdraw → DIR (balance direction)         │
│     ├── borrow/repay → DIR (debt direction)                │
│     ├── swap → DIR (price direction)                       │
│     ├── liquidate → COL-LIQ (trigger conditions)           │
│     └── transfer → ACC-CON (conservation)                  │
│                                                             │
│  3. IDENTIFY ACCESS PATTERNS                                │
│     │                                                       │
│     ├── onlyOwner → ACL-ROL                                │
│     ├── whenNotPaused → ACL-STA                            │
│     └── health checks → COL-RAT                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 7.2 Category Quick Reference

| Category | Key Question | First Check |
|----------|--------------|-------------|
| ACC | "Do totals match sums?" | `totalSupply == Σ balances` |
| COL | "Is it healthy enough?" | `healthFactor >= 1` |
| STM | "Is transition valid?" | Check state enum |
| BND | "Is it within limits?" | Check cap variables |
| DIR | "Did it move correctly?" | Before/after comparison |
| TMP | "Is timing correct?" | Timestamp checks |
| ERC | "Does it follow standard?" | Standard functions |
| ORC | "Is data valid?" | Oracle call |
| ACL | "Is it authorized?" | Role/owner checks |

### 7.3 Severity Assignment

| Severity | Criteria | Category Examples |
|----------|----------|-------------------|
| **Critical** | Fund loss possible | ACC-SUM, COL-RAT, ACC-BAL |
| **High** | Protocol malfunction | STM-TRN, BND-CAP, ORC-REL |
| **Medium** | Degraded operation | TMP-MON, DIR-OPS |
| **Low** | Minor inconsistency | ERC (non-critical), ACL |
| **Info** | Best practice | Naming, documentation |

---

## Summary Statistics

| Metric | Value |
|--------|-------|
| Campaigns Analyzed | 60 |
| Total Properties Extracted | 500+ |
| Unique Patterns | 45+ |
| Protocol Types | 15+ |

### Category Distribution

| Category | Count | Percentage |
|----------|-------|------------|
| Accounting (ACC) | 125 | 25% |
| Collateralization (COL) | 75 | 15% |
| State Machine (STM) | 60 | 12% |
| Boundary (BND) | 60 | 12% |
| Directional (DIR) | 50 | 10% |
| Temporal (TMP) | 40 | 8% |
| ERC Compliance (ERC) | 40 | 8% |
| Oracle (ORC) | 25 | 5% |
| Access Control (ACL) | 15 | 3% |
| Other (OTH) | 10 | 2% |

---

**Document Version:** 2.0 (FINAL)
**Last Updated:** January 2026
**Cross-Reference:** See `02_PROPERTY_SCHEMA.md` for structured output format
