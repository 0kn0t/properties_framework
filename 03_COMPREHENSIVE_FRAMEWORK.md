# Comprehensive Framework for Smart Contract Property Testing

## The Solidity Invariant Testing Operational Manual

**Version 4.0 (FINAL) | January 2026**

**Framework:** Chimera-Compatible | Tool-Agnostic Design
**Campaigns Analyzed:** 60 Public Fuzzing Campaigns (100% Complete)

---

## Quick Start Guide

### For New Projects (5-Minute Setup)

```bash
# 1. Initialize Chimera structure
forge install Recon-Fuzz/chimera

# 2. Create test directory
mkdir -p test/recon/{properties,targets,trophies}

# 3. Copy template files
cp lib/chimera/templates/* test/recon/
```

### Essential Files Checklist
- [ ] `Setup.sol` - Actor configuration, protocol deployment
- [ ] `TargetFunctions.sol` - Handler functions (actions fuzzer can call)
- [ ] `Properties.sol` - Property assertions (inherits TargetFunctions)
- [ ] `BeforeAfter.sol` - State snapshot helpers
- [ ] `CryticTester.sol` - Echidna/Medusa entry point
- [ ] `PROPERTIES.md` - Human-readable documentation

### First 10 Invariants to Write
1. `totalSupply == sum(balanceOf)` - Supply accounting
2. `actualBalance >= virtualBalance` - Solvency
3. `healthFactor >= 1.0 for borrowers` - Collateralization
4. `state transitions are valid` - State machine
5. `value <= cap` - Boundary enforcement
6. `accumulator_after >= accumulator_before` - Monotonicity
7. `redeem(deposit(x)) <= x` - Roundtrip loss
8. `oracle.getPrice() does not revert` - Liveness
9. `onlyOwner functions restricted` - Access control
10. `fee <= MAX_FEE` - Parameter bounds

---

## Table of Contents

### Part I: Foundation
1. [Executive Summary](#1-executive-summary)
2. [Framework Overview](#2-framework-overview)
3. [Property Discovery Methodology](#3-property-discovery-methodology)
4. [Property Classification System](#4-property-classification-system)

### Part II: Implementation
5. [Chimera File Structure](#5-chimera-file-structure)
6. [Core Implementation Patterns](#6-core-implementation-patterns)
7. [Tool Configuration](#7-tool-configuration)
8. [Detection Patterns for AI](#8-detection-patterns-for-ai)

### Part III: Protocol-Specific Checklists
9. [Protocol Discovery Checklists](#9-protocol-discovery-checklists)
10. [Protocol-Specific Invariant Libraries](#10-protocol-specific-invariant-libraries)

### Part IV: Advanced Topics
11. [Advanced Implementation Patterns](#11-advanced-implementation-patterns)
12. [Academic Research Integration](#12-academic-research-integration)
13. [Naming Conventions](#13-naming-conventions)

### Part V: Reference
14. [Quality Checklist](#14-quality-checklist)
15. [Appendices](#15-appendices)

### Appendix
- [Appendix A: Additional Implementation Patterns (Advanced)](#appendix-a-additional-implementation-patterns-advanced)
  - A.1 Handler Separation Pattern
  - A.2 Two-Level Weighted Distribution
  - A.3 Call Instrumentation Pattern
  - A.4 Callback-Based Action Dispatch
  - A.5 Shortcut Composition Pattern
  - A.6 Pure Math Library Testing
  - A.7 Tick-Price Round-Trip Testing
  - A.8 Hierarchical Bitmap Toggle Testing
  - A.9 Actor Proxy Mechanism
  - A.10 Net Flow Rate Conservation
  - A.11 Cross-Language Testing Bridge
  - A.12 Error Taxonomy Pattern
  - A.13 Precondition-Action-Postcondition (PAP) Pattern
  - A.14 Price Movement Bounds Testing
  - A.15 Subscription Payment Testing

---

# Part I: Foundation

## 1. Executive Summary

This framework provides a comprehensive, commercial-grade methodology for identifying, classifying, implementing, and testing properties (invariants) in Solidity smart contracts. It is derived from:

- **60 public fuzzing campaigns** from leading security firms
- **Academic research** (IEEE S&P, FSE, NDSS papers)
- **Industry best practices** from top security firms
- **Real-world protocol analysis** across all major DeFi categories

### Key Deliverables

| Document | Purpose |
|----------|---------|
| `01_PROPERTY_CLASSIFICATION_TAXONOMY.md` | Property categorization & pattern detection |
| `02_PROPERTY_SCHEMA.md` | Structured JSON/YAML data format |
| `03_COMPREHENSIVE_FRAMEWORK.md` | This operational manual |

### Property Category Distribution

| Category | Code | Percentage | Description |
|----------|------|------------|-------------|
| Accounting | ACC | 25% | Sum equality, balance consistency |
| Collateralization | COL | 15% | Health ratios, liquidation |
| State Machine | STM | 12% | Valid transitions |
| Boundary | BND | 12% | Caps, minimums |
| Directional | DIR | 10% | Operation effects |
| Temporal | TMP | 8% | Time-based restrictions |
| ERC Compliance | ERC | 8% | Standard conformance |
| Oracle | ORC | 5% | Price feed reliability |
| Access Control | ACL | 3% | Permissions |
| Other | OTH | 2% | Protocol-specific |

---

## 2. Framework Overview

### 2.1 The Property Testing Lifecycle

```
┌─────────────────────────────────────────────────────────────────┐
│                    PROPERTY TESTING LIFECYCLE                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐    │
│  │ DISCOVER │ → │ CLASSIFY │ → │IMPLEMENT │ → │ VALIDATE │    │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘    │
│       │              │              │              │           │
│       ▼              ▼              ▼              ▼           │
│  - Protocol         - Category     - Chimera      - Echidna   │
│    analysis         - Type         - Handlers     - Medusa    │
│  - Documentation    - Severity     - Assertions   - Foundry   │
│  - Code review      - Scope        - Hooks        - Certora   │
│  - Historical       - Schema                                   │
│    exploits                                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Core Principles

1. **Start with 10 Essential Invariants** - Before any code, document fundamental truths
2. **Layer Property Types** - Invariants → GPOST → HSPOST → Unit Tests
3. **Combine Tools** - Fuzzing + Formal Verification + Manual Review
4. **Document Everything** - PROPERTIES.md with status tracking
5. **Continuous Verification** - CI/CD integration

### 2.3 Property Type Hierarchy

```
┌─────────────────────────────────────────────────────────────┐
│                    INVARIANTS (INV)                         │
│         (Must hold across ALL states)                       │
│   Checked: Between every action in test sequences           │
│   Example: totalSupply == sum(balances)                     │
├─────────────────────────────────────────────────────────────┤
│              GLOBAL POSTCONDITIONS (GPOST)                  │
│         (Must hold after ANY action)                        │
│   Checked: In __after() hook of every handler               │
│   Example: TCR >= MCR after any operation                   │
├─────────────────────────────────────────────────────────────┤
│         HANDLER-SPECIFIC POSTCONDITIONS (HSPOST)            │
│         (Must hold after SPECIFIC actions)                  │
│   Checked: At end of specific handler functions             │
│   Example: balance increased after deposit                  │
├─────────────────────────────────────────────────────────────┤
│                   PRECONDITIONS (PRE)                       │
│         (Must be true BEFORE action)                        │
│   Checked: Before action execution (require/revert)         │
│   Example: user is healthy before borrow                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Property Discovery Methodology

### 3.1 Phase 1: Protocol Understanding

#### Step 1: Identify Protocol Type
```
DEX/AMM              → Swap, liquidity, fee properties
Lending              → Collateral, interest, liquidation properties
CDP                  → ICR, TCR, redemption properties
Vault (ERC4626)      → Share/asset conversion, roundtrip properties
Governance           → Voting, state machine properties
Stablecoin           → Peg, collateral, supply properties
Rebasing Token       → Credits, opt-in/out properties
Bridge               → Message passing, finality properties
Streaming Payments   → Cycle deltas, time-warp, full drain properties
Options/Derivatives  → Collateralization, expiry, settlement properties
Self-Repaying Loans  → Yield direction, debt ceiling properties
Cross-Chain Vaults   → Async requests, fulfillment, escrow properties
```

#### Step 2: Documentation Review
- [ ] Read protocol whitepaper/documentation
- [ ] Review existing tests and their assertions
- [ ] Study similar protocol implementations
- [ ] Analyze historical exploits in same category

#### Step 3: State Variable Inventory
```solidity
// Create inventory of all state variables
struct StateInventory {
    // Balances
    mapping(address => uint256) balances;
    uint256 totalSupply;

    // Protocol-specific
    uint256 totalBorrowed;
    uint256 totalCollateral;

    // Configuration
    uint256 cap;
    uint256 fee;
}
```

### 3.2 Phase 2: Property Identification

#### The 10 Essential Invariant Questions

| # | Question | Property Type |
|---|----------|---------------|
| 1 | What values must sum to what totals? | Accounting |
| 2 | What balances must match what accounting? | Balance Consistency |
| 3 | What ratios must stay above thresholds? | Collateralization |
| 4 | What must never revert? | Reliability |
| 5 | What must always increase/decrease? | Monotonicity |
| 6 | What caps must never be exceeded? | Boundary |
| 7 | What state transitions are valid? | State Machine |
| 8 | What access controls must hold? | Permissions |
| 9 | What must not change after certain actions? | Conservation |
| 10 | What rounding must favor which party? | Precision |

### 3.3 Phase 3: Property Prioritization

#### Severity Classification

| Severity | Definition | Examples |
|----------|------------|----------|
| **Critical** | Violation = immediate fund loss | Solvency, total supply |
| **High** | Violation = potential fund loss | Collateral ratios, liquidation |
| **Medium** | Violation = protocol malfunction | State transitions, caps |
| **Low** | Violation = minor inconsistency | Dust amounts, rounding |
| **Informational** | Best practice | Code quality |

#### Prioritization Matrix

```
High Impact + Easy to Test = Priority 1 (Do First)
High Impact + Hard to Test = Priority 2 (Do with Care)
Low Impact + Easy to Test = Priority 3 (Do for Coverage)
Low Impact + Hard to Test = Priority 4 (Do if Time Permits)
```

---

## 4. Property Classification System

### 4.1 Master Category Reference

| Category | Code | Subcodes | Focus Area |
|----------|------|----------|------------|
| Accounting | ACC | ACC-SUM, ACC-BAL | Sum equality, balance consistency |
| Collateralization | COL | COL-RAT, COL-LIQ | Health ratios, liquidation |
| State Machine | STM | STM-TRN, STM-TERM | Transitions, lifecycle |
| Boundary | BND | BND-CAP, BND-MIN | Caps, minimums, ranges |
| Directional | DIR | DIR-INC, DIR-DEC | Operation effects |
| Temporal | TMP | TMP-ORD, TMP-LOCK | Time-based restrictions |
| ERC Compliance | ERC | ERC-20, ERC-4626 | Standard conformance |
| Oracle | ORC | ORC-LIVE, ORC-CONS | Price feed reliability |
| Access Control | ACL | ACL-AUTH, ACL-ROLE | Permissions |
| Other | OTH | - | Protocol-specific |

### 4.2 Property Naming Convention (Chimera Standard)

```
{PROTOCOL}_{MODULE}_{TYPE}_{ID}

PROTOCOL: 2-4 letter code for your protocol
MODULE:   Component (POOL, VAULT, GOV, ORACLE, SWAP, CDP)
TYPE:     INV (invariant), GPOST (global post), HSPOST (handler post), PRE (precondition)
ID:       Sequential (01, 02, ...)

Examples:
- LEND_POOL_INV_01    (Lending pool invariant #1)
- DEX_SWAP_HSPOST_03  (DEX swap handler postcondition #3)
- CDP_VAULT_GPOST_12  (CDP vault global postcondition #12)
```

### 4.3 Function Naming by Tool

| Tool | Invariant Function | Assertion Method |
|------|-------------------|------------------|
| Chimera | `property_propertyName()` | `t(condition, "ID")` |
| Echidna | `echidna_propertyName()` | `assert(condition)` |
| Medusa | `property_propertyName()` | `assert(condition)` |
| Foundry | `invariant_propertyName()` | `assertEq/assertTrue` |

---

# Part II: Implementation

## 5. Chimera File Structure

### 5.1 Standard Directory Layout

```
test/recon/
├── properties/               # Property implementations by category
│   ├── AccountingProperties.sol
│   ├── CollateralProperties.sol
│   └── StateProperties.sol
├── targets/                  # Target contracts for testing
├── trophies/                 # Found bugs/exploits for regression
├── BeforeAfter.sol           # State snapshot helpers
├── CryticTester.sol          # Echidna/Medusa entry point
├── CryticToFoundry.t.sol     # Foundry reproduction helper
├── PROPERTIES.md             # Property documentation
├── Properties.sol            # Property aggregator (inherits all)
├── Setup.sol                 # Test setup and actor configuration
└── TargetFunctions.sol       # Handler functions (actions)
```

### 5.2 Core Files Explained

| File | Purpose |
|------|---------|
| `Setup.sol` | Inherits from Chimera's `BaseSetup`, configures actors and protocol |
| `TargetFunctions.sol` | Contains all handler functions that fuzzer will call |
| `BeforeAfter.sol` | Captures state snapshots before/after actions |
| `Properties.sol` | Aggregates all property checks, inherits from `TargetFunctions` |
| `CryticTester.sol` | Entry point for Echidna/Medusa, inherits from `Properties` |
| `PROPERTIES.md` | Human-readable property documentation with status tracking |

---

## 6. Core Implementation Patterns

### 6.1 Setup.sol Template

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import {BaseSetup} from "@chimera/BaseSetup.sol";

abstract contract Setup is BaseSetup {

    // Protocol contracts
    YourProtocol protocol;
    YourToken token;

    // Test actors
    address[] internal actors;
    address internal currentActor;

    // Constants
    uint256 constant MIN_AMOUNT = 1e6;
    uint256 constant MAX_AMOUNT = 1e24;
    uint256 constant NUM_ACTORS = 3;

    function setup() internal virtual override {
        // Deploy protocol
        protocol = new YourProtocol();
        token = new YourToken();

        // Setup actors
        for (uint256 i = 0; i < NUM_ACTORS; i++) {
            address actor = address(uint160(0x10000 + i));
            actors.push(actor);

            // Fund actors
            deal(address(token), actor, 1000 ether);

            // Approve protocol
            vm.prank(actor);
            token.approve(address(protocol), type(uint256).max);
        }
    }

    function _selectActor(uint8 seed) internal returns (address) {
        currentActor = actors[seed % actors.length];
        return currentActor;
    }

    function _bound(uint256 value, uint256 min, uint256 max) internal pure returns (uint256) {
        return min + (value % (max - min + 1));
    }
}
```

### 6.2 BeforeAfter.sol Template

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import {Setup} from "./Setup.sol";

abstract contract BeforeAfter is Setup {

    struct Vars {
        // Accounting
        uint256 totalSupply;
        uint256 totalBorrowed;
        uint256 userBalance;
        uint256 userDebt;

        // Ratios
        uint256 healthFactor;
        uint256 tcr;

        // Indices (monotonicity)
        uint256 liquidityIndex;
        uint256 borrowIndex;

        // Temporal
        uint256 timestamp;
        uint256 lastUpdate;
    }

    Vars internal _before;
    Vars internal _after;

    function __before() internal {
        _before = _captureState();
    }

    function __after() internal {
        _after = _captureState();
        _checkGlobalPostconditions();
    }

    function _captureState() internal view returns (Vars memory v) {
        v.totalSupply = token.totalSupply();
        v.totalBorrowed = protocol.totalBorrowed();
        v.userBalance = token.balanceOf(currentActor);
        v.userDebt = protocol.debtOf(currentActor);
        v.healthFactor = protocol.healthFactor(currentActor);
        v.liquidityIndex = protocol.liquidityIndex();
        v.borrowIndex = protocol.borrowIndex();
        v.timestamp = block.timestamp;
        v.lastUpdate = protocol.lastUpdate();
    }

    function _checkGlobalPostconditions() internal virtual;
}
```

### 6.3 TargetFunctions.sol Template

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import {BeforeAfter} from "./BeforeAfter.sol";
import {Asserts} from "@chimera/Asserts.sol";

contract TargetFunctions is BeforeAfter, Asserts {

    function handler_deposit(uint256 amount, uint8 actorSeed) external {
        // Select actor
        address actor = _selectActor(actorSeed);

        // Clamp input
        amount = _bound(amount, MIN_AMOUNT, MAX_AMOUNT);

        // Capture before state
        __before();

        // Execute action
        vm.prank(actor);
        try protocol.deposit(amount, actor) {
            // Capture after state
            __after();

            // HSPOST: Handler-specific postconditions
            gte(_after.userBalance, _before.userBalance, "DEPOSIT_HSPOST_01");
            gte(_after.totalSupply, _before.totalSupply, "DEPOSIT_HSPOST_02");
        } catch {
            // Expected failure - no postconditions to check
        }
    }

    function handler_withdraw(uint256 amount, uint8 actorSeed) external {
        address actor = _selectActor(actorSeed);
        uint256 maxWithdraw = protocol.maxWithdraw(actor);
        amount = _bound(amount, 0, maxWithdraw);

        __before();

        vm.prank(actor);
        try protocol.withdraw(amount, actor, actor) {
            __after();

            // HSPOST: Withdrawal postconditions
            lte(_after.userBalance, _before.userBalance, "WITHDRAW_HSPOST_01");
        } catch {
            // Expected failure
        }
    }

    function handler_borrow(uint256 amount, uint8 actorSeed) external {
        address actor = _selectActor(actorSeed);
        amount = _bound(amount, MIN_AMOUNT, MAX_AMOUNT);

        __before();

        vm.prank(actor);
        try protocol.borrow(amount) {
            __after();

            // HSPOST: Borrow postconditions
            gt(_after.userDebt, _before.userDebt, "BORROW_HSPOST_01");
            lt(_after.healthFactor, _before.healthFactor, "BORROW_HSPOST_02");
        } catch {
            // Expected failure
        }
    }
}
```

### 6.4 Properties.sol Template

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import {TargetFunctions} from "./TargetFunctions.sol";

abstract contract Properties is TargetFunctions {

    //////////////////////////////////////////////
    // INVARIANTS - Checked between all actions //
    //////////////////////////////////////////////

    /// @notice ACC-SUM: Total supply equals sum of balances
    function property_supply_equals_balances() public view returns (bool) {
        uint256 sum;
        for (uint256 i = 0; i < actors.length; i++) {
            sum += token.balanceOf(actors[i]);
        }
        // Include protocol balance
        sum += token.balanceOf(address(protocol));
        return token.totalSupply() == sum;
    }

    /// @notice ACC-BAL: Protocol is solvent
    function property_solvency() public view returns (bool) {
        return token.balanceOf(address(protocol)) >= protocol.totalVirtualBalance();
    }

    /// @notice COL-RAT: All borrowers maintain health
    function property_health_maintained() public view returns (bool) {
        for (uint256 i = 0; i < actors.length; i++) {
            if (protocol.hasDebt(actors[i])) {
                if (protocol.healthFactor(actors[i]) < 1e18) {
                    return false;
                }
            }
        }
        return true;
    }

    /// @notice BND-CAP: Supply cap enforced
    function property_supply_cap() public view returns (bool) {
        return token.totalSupply() <= protocol.supplyCap();
    }

    ////////////////////////////////////////////////
    // GLOBAL POSTCONDITIONS - In __after() hook  //
    ////////////////////////////////////////////////

    function _checkGlobalPostconditions() internal override {
        // GPOST-01: Indices never decrease (monotonicity)
        gte(_after.liquidityIndex, _before.liquidityIndex, "GPOST_01_LIQ_INDEX");
        gte(_after.borrowIndex, _before.borrowIndex, "GPOST_01_BORROW_INDEX");

        // GPOST-02: Timestamp ordering
        gte(_after.timestamp, _before.timestamp, "GPOST_02_TIMESTAMP");
        gte(_after.lastUpdate, _before.lastUpdate, "GPOST_02_LAST_UPDATE");
    }
}
```

### 6.5 CryticTester.sol Template

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import {Properties} from "./Properties.sol";
import {CryticAsserts} from "@chimera/CryticAsserts.sol";

contract CryticTester is Properties, CryticAsserts {

    constructor() {
        setup();
    }

    // Echidna/Medusa entry points (property mode)

    function echidna_supply_equals_balances() public returns (bool) {
        return property_supply_equals_balances();
    }

    function echidna_solvency() public returns (bool) {
        return property_solvency();
    }

    function echidna_health_maintained() public returns (bool) {
        return property_health_maintained();
    }

    function echidna_supply_cap() public returns (bool) {
        return property_supply_cap();
    }
}
```

### 6.6 Ghost Variable Tracking Pattern

```solidity
/// @title Ghost Variables - Aggregate State Tracking
abstract contract GhostTracking is Setup {

    // Ghost variables - not in actual protocol
    uint256 public ghost_totalDeposited;
    uint256 public ghost_totalWithdrawn;
    mapping(address => uint256) public ghost_userDeposits;

    function _updateGhostDeposit(address user, uint256 amount) internal {
        ghost_totalDeposited += amount;
        ghost_userDeposits[user] += amount;
    }

    function _updateGhostWithdraw(address user, uint256 amount) internal {
        ghost_totalWithdrawn += amount;
        ghost_userDeposits[user] -= amount;
    }

    // Invariant using ghost state
    function property_ghost_matches_protocol() public view returns (bool) {
        return ghost_totalDeposited - ghost_totalWithdrawn == protocol.totalAssets();
    }
}
```

### 6.7 Error Taxonomy Pattern

```solidity
/// @title Error Taxonomy - Specific Exception Validation
abstract contract ErrorTaxonomy {

    // Known valid exceptions
    bytes4 constant ERR_INSUFFICIENT_BALANCE = bytes4(keccak256("InsufficientBalance()"));
    bytes4 constant ERR_INVALID_AMOUNT = bytes4(keccak256("InvalidAmount()"));
    bytes4 constant ERR_UNAUTHORIZED = bytes4(keccak256("Unauthorized()"));
    bytes4 constant ERR_UNHEALTHY = bytes4(keccak256("HealthFactorTooLow()"));

    function _isKnownError(bytes memory reason) internal pure returns (bool) {
        if (reason.length < 4) return false;
        bytes4 selector = bytes4(reason);

        return selector == ERR_INSUFFICIENT_BALANCE ||
               selector == ERR_INVALID_AMOUNT ||
               selector == ERR_UNAUTHORIZED ||
               selector == ERR_UNHEALTHY;
    }

    function handler_action(uint256 param) external {
        try protocol.action(param) {
            // Success - validate postconditions
        } catch (bytes memory reason) {
            // Only allow documented exceptions
            if (!_isKnownError(reason)) {
                // Unknown error = potential bug
                revert("Unknown error");
            }
        }
    }
}
```

---

## 7. Tool Configuration

### 7.1 Echidna Configuration

```yaml
# echidna.yaml
testLimit: 100000
seqLen: 100
shrinkLimit: 5000
contractAddr: "0x00a329c0648769A73afAc7F9381E08FB43dBEA72"
deployer: "0x00a329c0648769A73afAc7F9381E08FB43dBEA72"
sender: ["0x10000", "0x20000", "0x30000"]
coverage: true
corpusDir: "corpus"
workers: 8
maxGas: 12500000
testMode: "property"
```

### 7.2 Medusa Configuration

```json
{
  "fuzzing": {
    "workers": 8,
    "workerResetLimit": 50,
    "timeout": 0,
    "testLimit": 100000,
    "callSequenceLength": 100,
    "corpusDirectory": "corpus",
    "coverageEnabled": true
  },
  "testing": {
    "stopOnFailedTest": false,
    "targetContracts": ["CryticTester"],
    "propertyTesting": {
      "enabled": true,
      "testPrefixes": ["property_", "echidna_"]
    }
  }
}
```

### 7.3 Foundry Configuration

```toml
# foundry.toml
[profile.default]
src = "src"
out = "out"
libs = ["lib"]
solc = "0.8.19"

[invariant]
runs = 256
depth = 100
fail_on_revert = false
shrink_run_limit = 5000

[fuzz]
runs = 10000
max_test_rejects = 65536
```

---

## 8. Detection Patterns for AI

### 8.1 Code Patterns to Property Mapping

| Code Pattern | Suggested Property | Category |
|--------------|-------------------|----------|
| `mapping(address => uint256) balances` | Sum equality with totalSupply | Accounting |
| `uint256 public totalSupply` | Sum of balances check | Accounting |
| `require(healthFactor >= MIN)` | Health maintenance invariant | Collateralization |
| `uint256 public cap` | Cap enforcement | Boundary |
| `enum Status { A, B, C }` | State machine transitions | State Machine |
| `uint256 public lastUpdate` | Timestamp ordering | Temporal |
| `onlyOwner` modifier | Access control | Permissions |
| `price` or `oracle` | Price feed reliability | Oracle |

### 8.2 Function Signature Patterns

```
deposit(uint256 amount)     → Balance increase, supply increase
withdraw(uint256 amount)    → Balance decrease, supply decrease
borrow(uint256 amount)      → Debt increase, health decrease
repay(uint256 amount)       → Debt decrease, health increase
transfer(address, uint256)  → Conservation of value
swap(...)                   → Price movement direction
liquidate(...)              → Only if unhealthy
```

### 8.3 Variable Name Patterns

```
total*         → Aggregation property (sum equality)
*Balance       → Balance consistency check
*Supply        → Supply cap or sum equality
*Debt          → Debt accounting
*Rate          → Interest or exchange rate
*Ratio         → Collateralization check
*Cap/*Limit    → Boundary constraint
*Timestamp     → Temporal ordering
*Status/*State → State machine
```

---

# Part III: Protocol-Specific Checklists

## 9. Protocol Discovery Checklists

### 9.1 DEX/AMM Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Pricing** | Does price move in correct direction after swap? | Directional | DEX_DIR_01 |
| **Pricing** | Is slippage bounded by user specification? | Boundary | DEX_BND_01 |
| **Pricing** | Is constant product (x*y=k) preserved? | Accounting | DEX_ACC_01 |
| **Fees** | Are fees correctly collected on swaps? | Accounting | DEX_ACC_02 |
| **Fees** | Do LP fees accumulate correctly? | Monotonicity | DEX_DIR_02 |
| **Liquidity** | Are shares proportional to contribution? | Accounting | DEX_ACC_03 |
| **Liquidity** | Is share inflation attack prevented? | Security | DEX_BND_02 |
| **Reserves** | Do reserves match token balances? | Balance Consistency | DEX_ACC_04 |
| **Ticks** | Are tick boundaries enforced (concentrated)? | Boundary | DEX_BND_03 |
| **Ticks** | Is tick ordering maintained? | Data Structure | DEX_STM_01 |

### 9.2 Lending Protocol Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Supply** | Does totalSupply == sum(balanceOf)? | Accounting | LEND_ACC_01 |
| **Debt** | Does totalBorrowed == sum(debtOf)? | Accounting | LEND_ACC_02 |
| **Solvency** | Is actualBalance >= virtualBalance? | Balance Consistency | LEND_ACC_03 |
| **Health** | Can unhealthy users borrow more? (should fail) | Access Control | LEND_ACL_01 |
| **Health** | Is liquidation only triggered when unhealthy? | State Machine | LEND_STM_01 |
| **Interest** | Does interest accumulator only increase? | Monotonicity | LEND_DIR_01 |
| **Caps** | Is supply cap enforced? | Boundary | LEND_BND_01 |
| **Caps** | Is borrow cap enforced? | Boundary | LEND_BND_02 |
| **Oracle** | Does price feed never revert? | Reliability | LEND_ORC_01 |
| **Operations** | Does deposit increase health factor? | Directional | LEND_DIR_02 |
| **Operations** | Does borrow decrease health factor? | Directional | LEND_DIR_03 |

### 9.3 CDP Protocol Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Ordering** | Is sorted list maintained in ICR order? | Data Structure | CDP_STM_01 |
| **TCR** | Does TCR = sum(coll)*price / sum(debt)? | Accounting | CDP_ACC_01 |
| **ICR** | Is ICR >= MCR for all CDPs (normal mode)? | Collateralization | CDP_COL_01 |
| **Recovery** | Does recovery mode trigger at CCR? | State Machine | CDP_STM_02 |
| **Liquidation** | Does TCR improve after liquidation? | Directional | CDP_DIR_01 |
| **Liquidation** | Are liquidation preconditions enforced? | Access Control | CDP_ACL_01 |
| **Redemption** | Do redemptions reduce total debt? | Directional | CDP_DIR_02 |
| **Minimums** | Is minimum collateral enforced? | Boundary | CDP_BND_01 |
| **Redistribution** | Is bad debt redistribution bounded? | Boundary | CDP_BND_02 |
| **Grace Period** | Are temporal guardrails enforced? | Temporal | CDP_TMP_01 |

### 9.4 ERC4626 Vault Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Non-Revert** | Does asset() never revert? | Reliability | V_ORC_01 |
| **Non-Revert** | Does totalAssets() never revert? | Reliability | V_ORC_02 |
| **Non-Revert** | Do max*() functions never revert? | Reliability | V_ORC_03 |
| **Roundtrip** | Is redeem(deposit(a)) <= a? | Directional | V_DIR_01 |
| **Roundtrip** | Is withdraw(mint(s)) >= s? | Directional | V_DIR_02 |
| **Preview** | Is previewDeposit <= actual shares? | Accounting | V_ACC_01 |
| **Preview** | Is previewWithdraw >= actual shares? | Accounting | V_ACC_02 |
| **Independence** | Are conversions caller-independent? | Access Control | V_ACL_01 |
| **Inflation** | Is share price manipulation prevented? | Security | V_BND_01 |

### 9.5 Governance/Voting Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Voting** | Does total votes == sum(individual votes)? | Accounting | GOV_ACC_01 |
| **State** | Are state transitions valid only? | State Machine | GOV_STM_01 |
| **Timing** | Are time delays enforced? | Temporal | GOV_TMP_01 |
| **Quorum** | Is quorum requirement enforced? | Boundary | GOV_BND_01 |
| **Delegation** | Is vote delegation consistent? | Accounting | GOV_ACC_02 |
| **Execution** | Can only passed proposals execute? | Access Control | GOV_ACL_01 |
| **Finality** | Are executed proposals final? | State Machine | GOV_STM_02 |

### 9.6 Streaming Payments Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Accounting** | Does deposited >= streamed >= withdrawable >= withdrawn? | Accounting | STRM_ACC_01 |
| **Deltas** | Do stream deltas sum to zero across cycles? | Accounting | STRM_ACC_02 |
| **Time** | Is startTime <= cliffTime < endTime? | Temporal | STRM_TMP_01 |
| **Status** | Are status transitions valid only? | State Machine | STRM_STM_01 |
| **Drain** | Are all funds recoverable (full drain)? | Liveness | STRM_ORC_01 |
| **Cliff** | Is no streaming before cliff? | Temporal | STRM_TMP_02 |

### 9.7 Options/Derivatives Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Collateral** | Is collateral >= minCollateralization * debt? | Collateralization | OPT_COL_01 |
| **Backing** | Is each option backed by collateral? | Accounting | OPT_ACC_01 |
| **Expiry** | Can exercise only before expiry? | Temporal | OPT_TMP_01 |
| **Settlement** | Is settlement at oracle price at expiry? | Accounting | OPT_ACC_02 |
| **Claims** | Can only option holders exercise? | Access Control | OPT_ACL_01 |
| **Solvency** | Is vault collateral >= outstanding options? | Collateralization | OPT_COL_02 |
| **Strike** | Is strike price immutable after creation? | State Machine | OPT_STM_01 |

### 9.8 Self-Repaying Loan Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Debt** | Is debt <= collateral * maxLTV? | Collateralization | ALCH_COL_01 |
| **Yield** | Does harvested yield only decrease debt? | Directional | ALCH_DIR_01 |
| **Minimum** | Is collateral >= minimumCollateral? | Boundary | ALCH_BND_01 |
| **Safety** | Are positions never liquidatable (self-repay)? | State Machine | ALCH_STM_01 |
| **Backing** | Is synthetic supply <= underlying value? | Collateralization | ALCH_COL_02 |
| **Distribution** | Is yield distributed proportionally? | Accounting | ALCH_ACC_01 |
| **Transmuter** | Is transmuter exchange rate == 1:1? | Accounting | ALCH_ACC_02 |

### 9.9 Bridge/Cross-Chain Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Supply** | Is cross-chain supply consistent? | Accounting | BRG_ACC_01 |
| **Finality** | Are messages processed once only? | State Machine | BRG_STM_01 |
| **Ordering** | Is message ordering preserved? | Data Structure | BRG_STM_02 |
| **Timeouts** | Are timeout refunds working? | Liveness | BRG_TMP_01 |
| **Validation** | Are message proofs validated? | Security | BRG_ACL_01 |
| **Rate Limits** | Are transfer limits enforced? | Boundary | BRG_BND_01 |

### 9.10 Institutional Lending Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Domain Ordering** | Is domainStart <= domainEnd? | Data Structure | INST_STM_01 |
| **Payment Sorting** | Are sorted payments always sorted? | Data Structure | INST_STM_02 |
| **Interest Tracking** | Does outstandingInterest == sum(loan interests)? | Accounting | INST_ACC_01 |
| **Principal** | Does totalPrincipal == sum(loan principals)? | Accounting | INST_ACC_02 |
| **Issuance Rate** | Does issuanceRate == sum(payment rates)? | Accounting | INST_ACC_03 |
| **Unrealized Losses** | Are unrealizedLosses <= assetsUnderManagement? | Boundary | INST_BND_01 |
| **Non-Default** | Is unrealizedLosses == 0 when no defaults? | State Machine | INST_STM_03 |
| **AUM Calculation** | Is AUM == sum(principal + outstandingInterest)? | Accounting | INST_ACC_04 |
| **Withdrawal Queue** | Does sum(request.shares) == totalShares? | Accounting | INST_ACC_05 |
| **Pool Permission** | Is permissionLevel <= 3? | Boundary | INST_BND_02 |

### 9.11 Multi-Ilk Lending Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Lender Deposits** | Do ghost deposits match on-chain balances? | Accounting | ILKLEND_ACC_01 |
| **Supply Integrity** | Does sum(lender balances) + treasury == totalSupply? | Accounting | ILKLEND_ACC_02 |
| **Solvency** | Is liquidity + debt >= totalSupply? | Collateralization | ILKLEND_COL_01 |
| **Per-Ilk Debt** | Does sum(borrower debts per ilk) == totalDebt(ilk)? | Accounting | ILKLEND_ACC_03 |
| **Collateral** | Does sum(gem + collateral) == totalGem in GemJoin? | Accounting | ILKLEND_ACC_04 |
| **Total Debt** | Does sum(ilk debt * rate) + unbacked == totalDebt? | Accounting | ILKLEND_ACC_05 |
| **Normalized Math** | Are normalized balances consistent with rates? | Accounting | ILKLEND_ACC_06 |
| **Utilization** | Does adaptive behavior match utilization state? | State Machine | ILKLEND_STM_01 |

### 9.12 Concentrated Liquidity AMM Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **LDF Monotonicity** | Is inverse cumulative amount >= cumulative amount? | Accounting | CONC_ACC_01 |
| **Distribution Progression** | Does next tick cumulative < current cumulative? | Data Structure | CONC_STM_01 |
| **Free Tokens** | Can users never profit from swap + reverse swap? | Security | CONC_SEC_01 |
| **Round-Trip** | Is swap(A→B) + swap(B→A) <= A (with fees)? | Accounting | CONC_ACC_02 |
| **Sqrt Price Bounds** | Is sqrtPrice within MIN_SQRT_PRICE..MAX_SQRT_PRICE? | Boundary | CONC_BND_01 |
| **Fee Growth** | Does feeGrowthGlobal only increase (monotonic)? | Monotonicity | CONC_DIR_01 |
| **Liquidity Conservation** | Does total liquidity increase after swap or decrease < 0.001%? | Accounting | CONC_ACC_03 |
| **Tick Validity** | Are ticks within MIN_TICK..MAX_TICK? | Boundary | CONC_BND_02 |
| **Shadow Accounting** | Does shadow delta == actual protocol delta? | Balance Consistency | CONC_ACC_04 |
| **Settlement** | Does currency delta decrease after settle? | Directional | CONC_DIR_02 |

### 9.13 Rebasing Token Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Credits Monotonicity** | Does creditsPerToken only decrease (rebase up)? | Monotonicity | REBASE_DIR_01 |
| **Total Credits** | Does sum(creditBalances) == totalCredits? | Accounting | REBASE_ACC_01 |
| **Opt-Out Balance** | Do non-rebasing accounts preserve exact balance? | Balance Consistency | REBASE_ACC_02 |
| **Opt-In Migration** | Does opt-in preserve balance (within rounding)? | Accounting | REBASE_ACC_03 |
| **Supply Consistency** | Does totalSupply == rebasingCredits / CPT + nonRebasingSupply? | Accounting | REBASE_ACC_04 |
| **Rounding Bounds** | Is rounding error <= 1 wei per transfer? | Boundary | REBASE_BND_01 |
| **Alternating Opt** | Does repeated opt-in/out preserve balance? | State Machine | REBASE_STM_01 |
| **Transfer Integrity** | Do transfers update credits correctly? | Accounting | REBASE_ACC_05 |

### 9.14 Wrapped Token Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **ETH Conservation** | Is ETH.balance >= totalSupply (allowing force push)? | Balance Consistency | WRAP_ACC_01 |
| **Ghost Tracking** | Does ghost balance == actual balance? | Accounting | WRAP_ACC_02 |
| **Deposit Integrity** | Does deposit increase totalSupply by msg.value? | Directional | WRAP_DIR_01 |
| **Withdraw Integrity** | Does withdraw decrease totalSupply by amount? | Directional | WRAP_DIR_02 |
| **Force Push Handling** | Is force-pushed ETH never withdrawable? | Security | WRAP_SEC_01 |
| **Non-Revert Withdraw** | Can holders always withdraw their balance? | Liveness | WRAP_ORC_01 |
| **Approval Consistency** | Does allowance update correctly on approve? | Accounting | WRAP_ACC_03 |
| **Transfer From** | Does transferFrom respect allowances? | Access Control | WRAP_ACL_01 |

### 9.15 Yield Strategy Vault Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Round Lifecycle** | Are round states sequential (Idle→Processing→Done)? | State Machine | YIELD_STM_01 |
| **Principal Protection** | Is shares.owner redeemable >= initial deposit? | Boundary | YIELD_BND_01 |
| **Yield Distribution** | Are yields distributed proportionally to shares? | Accounting | YIELD_ACC_01 |
| **Queue Ordering** | Are deposit/withdraw queues processed FIFO? | Data Structure | YIELD_STM_02 |
| **Epoch Isolation** | Are epoch funds isolated from pending ops? | Security | YIELD_SEC_01 |
| **Share Price Floor** | Is share price >= 1:1 with asset (no loss)? | Boundary | YIELD_BND_02 |
| **Claim Validity** | Can only depositors claim their shares? | Access Control | YIELD_ACL_01 |
| **Round Finalization** | Does round finalization update all accounting? | Accounting | YIELD_ACC_02 |

### 9.16 Extended Governance Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Action Counter** | Does action ID only increment (monotonic)? | Monotonicity | GOV_DIR_01 |
| **Terminal States** | Are canceled/executed/expired states immutable? | State Machine | GOV_STM_03 |
| **Executor Isolation** | Is execution context isolated to correct executor? | Security | GOV_SEC_01 |
| **Approval Threshold** | Is minApprovals <= totalApprovals to execute? | Boundary | GOV_BND_02 |
| **Disapproval Threshold** | Does minDisapprovals cancel action? | State Machine | GOV_STM_04 |
| **Timelock Range** | Is executionTime within minDelay..maxDelay? | Temporal | GOV_TMP_02 |
| **Permission Scope** | Are permissions checked per action type? | Access Control | GOV_ACL_02 |
| **Role Hierarchy** | Is role assignment validated against hierarchy? | Data Structure | GOV_STM_05 |
| **Action Guard Pre** | Does guard pre-check pass before execution? | State Machine | GOV_STM_06 |
| **Action Guard Post** | Does guard post-check pass after execution? | State Machine | GOV_STM_07 |

### 9.17 Data Structure Invariants Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Heap Parent** | Does parent.priority >= children.priority? | Data Structure | DS_STM_01 |
| **Heap Index** | Is indices[id] consistent with heap position? | Data Structure | DS_STM_02 |
| **Heap Size** | Is heap.length == number of active entries? | Accounting | DS_ACC_01 |
| **DLL Pointers** | Is prev[next[x]] == x and next[prev[x]] == x? | Data Structure | DS_STM_03 |
| **DLL Head/Tail** | Is prev[head] == 0 and next[tail] == 0? | Data Structure | DS_STM_04 |
| **DLL Length** | Is traversal length == stored count? | Accounting | DS_ACC_02 |
| **Insert Position** | Does insert at correct position in sorted structure? | Data Structure | DS_STM_05 |
| **Remove Cleanup** | Does remove clear all pointers? | Data Structure | DS_STM_06 |
| **Gas Bounds** | Are gas costs O(log n) for heap operations? | Performance | DS_BND_01 |

### 9.18 Multi-Role Stablecoin Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Role Hierarchy** | Is owner > admin > minter hierarchy enforced? | Access Control | STABLE_ACL_01 |
| **Minter Allowance** | Is minting <= minterAllowance[minter]? | Boundary | STABLE_BND_01 |
| **Blacklist Enforcement** | Can blacklisted addresses not transfer? | Access Control | STABLE_ACL_02 |
| **Pause Effect** | Do all transfers fail when paused? | State Machine | STABLE_STM_01 |
| **Mint Allowance Decrease** | Does minting decrease allowance correctly? | Accounting | STABLE_ACC_01 |
| **Role Assignment** | Can only authorized roles assign sub-roles? | Access Control | STABLE_ACL_03 |
| **Burn Authorization** | Can only minters burn (and only their own)? | Access Control | STABLE_ACL_04 |
| **Total Supply** | Does totalSupply == sum(balanceOf)? | Accounting | STABLE_ACC_02 |
| **Upgrade Safety** | Is storage layout preserved after upgrade? | Security | STABLE_SEC_01 |

### 9.19 Vesting/Escrow Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Award Immutability** | Is award amount immutable after creation? | State Machine | VEST_STM_01 |
| **Cliff Enforcement** | Is no vesting before cliff timestamp? | Temporal | VEST_TMP_01 |
| **Linear Progression** | Does vested amount increase linearly with time? | Directional | VEST_DIR_01 |
| **Full Vest** | Is 100% vested at end timestamp? | Boundary | VEST_BND_01 |
| **Claim Idempotence** | Does claiming twice not double-pay? | State Machine | VEST_STM_02 |
| **Revocation Effect** | Does revoke stop future vesting? | State Machine | VEST_STM_03 |
| **Manager Authorization** | Can only manager modify awards? | Access Control | VEST_ACL_01 |
| **Total Cap** | Is sum(awards) <= allocation cap? | Boundary | VEST_BND_02 |
| **Time Ordering** | Is bgn <= clf <= fin for all awards? | Temporal | VEST_TMP_02 |
| **Received Bounds** | Is received <= total for all awards? | Boundary | VEST_BND_03 |

### 9.20 Async Vault Checklist (ERC-7540)

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Conversion Consistency** | Does convertToAssets(totalSupply) == totalAssets? | Accounting | ASYNC_ACC_01 |
| **Share Conversion** | Does convertToShares(totalAssets) == totalSupply? | Accounting | ASYNC_ACC_02 |
| **Max Functions Liveness** | Do max* functions never revert? | Liveness | ASYNC_ORC_01 |
| **Claim Boundary** | Does claiming more than max always revert? | Boundary | ASYNC_BND_01 |
| **Request Balance** | Does requestRedeem revert if shares < amount? | Balance Validation | ASYNC_ACC_03 |
| **Preview Revert (Async)** | Do preview* functions always revert for async? | State Machine | ASYNC_STM_01 |
| **Functional Consistency** | If max[method] > 0, then method(max) succeeds? | Liveness | ASYNC_ORC_02 |
| **Shares Received** | Is sum(shares received) <= sum(fulfilled requests)? | Accounting | ASYNC_ACC_04 |
| **Assets Received** | Is sum(assets on redeem) <= sum(fulfilled payouts)? | Accounting | ASYNC_ACC_05 |

### 9.21 Credit Position Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Minimum Borrow** | Do credit positions meet minimum borrow token requirements? | Boundary | CREDIT_BND_01 |
| **Tenor Bounds** | Is loan tenor within [minTenor, maxTenor] bounds? | Boundary | CREDIT_BND_02 |
| **Position Counts** | Is count(credit positions) >= count(debt positions)? | Accounting | CREDIT_ACC_01 |
| **Position Immutability** | Is CreditPosition.debtPositionId immutable? | State Machine | CREDIT_STM_01 |
| **Credit-Debt Balance** | Does SUM(outstanding credit) == SUM(outstanding debt)? | Accounting | CREDIT_ACC_02 |
| **Token Coverage** | Is SUM(credit) <= SUM(debt tokens)? | Accounting | CREDIT_ACC_03 |
| **No Underwater Ops** | Do operations never leave any user underwater? | Safety | CREDIT_SEC_01 |
| **Underwater Restrictions** | Can underwater users not borrow? | Access Control | CREDIT_ACL_01 |

### 9.22 RWA Token Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Wrap Value Conservation** | Does wrap(X) => shares += X * MULTIPLIER? | Accounting | RWA_ACC_01 |
| **Unwrap Roundtrip** | Is wrap(unwrap(shares)) <= shares? | Directional | RWA_DIR_01 |
| **Unwrap Minimum** | Does unwrap(shares < threshold) revert? | Boundary | RWA_BND_01 |
| **Balance Calculation** | Is balanceOf == shares * price / SCALE? | Accounting | RWA_ACC_02 |
| **Price Monotonicity** | Is price monotonically increasing or stable? | Monotonicity | RWA_DIR_02 |
| **Oracle Integration** | Does price update correctly from oracle? | Oracle | RWA_ORC_01 |

### 9.23 Reward Distribution Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Epoch Ordering** | Is currentEpoch >= lastUpdated? | Temporal | REWARD_TMP_01 |
| **Accumulator Ordering** | Is globalAccumulator >= userAccumulator? | Accounting | REWARD_ACC_01 |
| **LastUpdated Monotonic** | Does lastUpdated only increase? | Monotonicity | REWARD_DIR_01 |
| **Accumulator Monotonic** | Does accumulator only increase? | Monotonicity | REWARD_DIR_02 |
| **Storage Update** | Are storageAmounts updated after registerReward? | Accounting | REWARD_ACC_02 |
| **Token Transfer** | Are correct tokens transferred after registerReward? | Accounting | REWARD_ACC_03 |
| **Spillover Cleared** | Is spillover cleared after claim? | State Machine | REWARD_STM_01 |

### 9.24 Cross-Chain Vault Aggregator Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Multi-Standard** | Are ERC4626/5115/7540 operations handled correctly? | ERC Compliance | XCHAIN_ERC_01 |
| **Escrow Coverage** | Does escrow balance cover all pending requests? | Balance Consistency | XCHAIN_ACC_01 |
| **PPS Consistency** | Is price-per-share consistent across oracle updates? | Oracle | XCHAIN_ORC_01 |
| **Fulfillment** | Are async requests fulfilled correctly? | State Machine | XCHAIN_STM_01 |
| **Fees** | Are performance/management fees correctly extracted? | Accounting | XCHAIN_ACC_02 |
| **Share Solvency** | Is totalSupply == sum(userBalances) + balanceOf(escrow)? | Accounting | XCHAIN_ACC_03 |

### 9.25 Message Aggregator Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Replay Prevention** | Can messages be executed only once? | State Machine | MSG_STM_01 |
| **Consensus** | Do multi-signer proofs validate correctly? | Access Control | MSG_ACL_01 |
| **Recovery Period** | Does recovery require challenge period? | Temporal | MSG_TMP_01 |
| **Disputes** | Do disputes reset recovery state? | State Machine | MSG_STM_02 |
| **Message Ordering** | Is message ordering preserved? | Data Structure | MSG_STM_03 |
| **Received Bounds** | Is receivedCount <= sentCount + recoveredCount? | Accounting | MSG_ACC_01 |

### 9.26 Multi-Strategy Vault Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Strategy Conservation** | Does removing strategy preserve balances? | Balance Consistency | STRAT_ACC_01 |
| **Rebalance Safety** | Is rebalance within slippage tolerance? | Boundary | STRAT_BND_01 |
| **Deposit Distribution** | Are deposits allocated correctly across strategies? | Accounting | STRAT_ACC_02 |
| **Minimum Strategies** | Does vault maintain at least 1 strategy? | Boundary | STRAT_BND_02 |
| **Cap Enforcement** | Are total asset caps respected? | Boundary | STRAT_BND_03 |
| **Solvency** | Is sum(converted assets) <= totalAssets()? | Accounting | STRAT_ACC_03 |

### 9.27 Staking Protocol Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **State Consistency** | Is staked >= locked? | Balance Consistency | STAKE_ACC_01 |
| **Unlock Bounds** | Is unlocked <= staked? | Balance Consistency | STAKE_ACC_02 |
| **Total Accounting** | Is totalStaked <= token.balanceOf(contract)? | Accounting | STAKE_ACC_03 |
| **History Ordering** | Are history[i].timestamp < history[i+1].timestamp? | Data Structure | STAKE_STM_01 |
| **Reward Accumulation** | Does reward index only increase? | Monotonicity | STAKE_DIR_01 |
| **Lockup Enforcement** | Are lockup periods enforced? | Temporal | STAKE_TMP_01 |
| **Slashing Bounds** | Is slashing bounded? | Boundary | STAKE_BND_01 |

### 9.28 Voting Escrow Checklist

| Category | Question | Property Type | Sample ID |
|----------|----------|---------------|-----------|
| **Non-Negative Bias** | Is lastPoint.bias >= 0? | Boundary | VE_BND_01 |
| **Non-Negative Slope** | Is lastPoint.slope >= 0? | Boundary | VE_BND_02 |
| **Lock Time Bounds** | Is endTime <= block.timestamp + MAXTIME? | Temporal | VE_TMP_01 |
| **Total Supply** | Does sum of individual locks == reported total? | Accounting | VE_ACC_01 |
| **Voting Power Decay** | Do power calculations align with decay model? | Accounting | VE_ACC_02 |
| **Supply Cap** | Is totalSupply <= tenYearSupplyCap? | Boundary | VE_BND_03 |
| **Critical Addresses** | Is owner != address(0) && minter != address(0)? | Access Control | VE_ACL_01 |

---

## 10. Protocol-Specific Invariant Libraries

### 10.1 Lending Protocol

```solidity
/// @title Lending Protocol Invariants
abstract contract LendingInvariants is Properties {

    /// @notice LEND_ACC_01: Supply accounting
    function property_LEND_ACC_01_supply_sum() public view returns (bool) {
        uint256 sum;
        for (uint256 i; i < actors.length; i++) {
            sum += aToken.balanceOf(actors[i]);
        }
        return aToken.totalSupply() == sum;
    }

    /// @notice LEND_ACC_02: Debt accounting
    function property_LEND_ACC_02_debt_sum() public view returns (bool) {
        uint256 sum;
        for (uint256 i; i < actors.length; i++) {
            sum += debtToken.balanceOf(actors[i]);
        }
        return debtToken.totalSupply() == sum;
    }

    /// @notice LEND_ACC_03: Solvency
    function property_LEND_ACC_03_solvency() public view returns (bool) {
        return underlying.balanceOf(address(pool)) >= pool.totalVirtualBalance();
    }

    /// @notice LEND_COL_01: Health factor enforcement
    function property_LEND_COL_01_health_factor() public view returns (bool) {
        for (uint256 i; i < actors.length; i++) {
            if (pool.hasDebt(actors[i])) {
                if (pool.healthFactor(actors[i]) < 1e18) {
                    return false;
                }
            }
        }
        return true;
    }

    /// @notice LEND_DIR_01: Index monotonicity (GPOST)
    function _checkLendingGPOST() internal {
        gte(_after.liquidityIndex, _before.liquidityIndex, "LEND_DIR_01_LIQ");
        gte(_after.borrowIndex, _before.borrowIndex, "LEND_DIR_01_BORROW");
    }
}
```

### 10.2 CDP Protocol

```solidity
/// @title CDP Protocol Invariants
abstract contract CDPInvariants is Properties {

    /// @notice CDP_ACC_01: TCR calculation
    function property_CDP_ACC_01_tcr() public view returns (bool) {
        uint256 totalColl = cdpManager.getSystemCollateral();
        uint256 totalDebt = cdpManager.getSystemDebt();
        uint256 price = priceFeed.getPrice();

        if (totalDebt == 0) return true;

        uint256 calculatedTCR = (totalColl * price) / totalDebt;
        uint256 reportedTCR = cdpManager.getTCR(price);

        return calculatedTCR == reportedTCR;
    }

    /// @notice CDP_COL_01: ICR >= MCR in normal mode
    function property_CDP_COL_01_icr_normal() public view returns (bool) {
        if (cdpManager.isRecoveryMode()) return true; // Skip in recovery

        bytes32[] memory cdps = sortedCdps.getAllCdps();
        uint256 price = priceFeed.getPrice();
        uint256 mcr = cdpManager.MCR();

        for (uint256 i; i < cdps.length; i++) {
            uint256 icr = cdpManager.getICR(cdps[i], price);
            if (icr < mcr) return false;
        }
        return true;
    }

    /// @notice CDP_STM_01: Sorted list ordering
    function property_CDP_STM_01_sorted_order() public view returns (bool) {
        bytes32 current = sortedCdps.getFirst();
        uint256 price = priceFeed.getPrice();

        while (current != bytes32(0)) {
            bytes32 next = sortedCdps.getNext(current);
            if (next != bytes32(0)) {
                uint256 currentNICR = cdpManager.getNICR(current);
                uint256 nextNICR = cdpManager.getNICR(next);
                if (currentNICR < nextNICR) return false;
            }
            current = next;
        }
        return true;
    }

    /// @notice CDP_DIR_01: TCR improves after liquidation (HSPOST)
    function _checkLiquidationHSPOST() internal {
        gt(_after.tcr, _before.tcr, "CDP_DIR_01_TCR_IMPROVE");
    }

    /// @notice CDP_TMP_01: Grace period state machine (GPOST)
    function _checkGracePeriodGPOST() internal {
        // L_14: Grace period unchanged if recovery mode persists
        if (_before.isRecoveryMode && _after.isRecoveryMode) {
            eq(_after.gracePeriodStart, _before.gracePeriodStart, "CDP_TMP_01_PERSIST");
        }
        // L_15: Grace period set when entering recovery mode
        if (!_before.isRecoveryMode && _after.isRecoveryMode) {
            eq(_after.gracePeriodStart, block.timestamp, "CDP_TMP_01_ENTRY");
        }
    }
}
```

### 10.3 Concentrated Liquidity AMM

```solidity
/// @title Concentrated Liquidity AMM Invariants
abstract contract ConcentratedAMMInvariants is Properties {

    /// @notice CONC_DIR_01: Price direction on swap
    function property_CONC_DIR_01_price_direction() public returns (bool) {
        if (_swapZeroForOne) {
            return _after.sqrtPriceX96 <= _before.sqrtPriceX96;
        } else {
            return _after.sqrtPriceX96 >= _before.sqrtPriceX96;
        }
    }

    /// @notice CONC_BND_01: Sqrt price bounds
    function property_CONC_BND_01_sqrt_bounds() public view returns (bool) {
        (uint160 sqrtPriceX96,,,) = pool.slot0();
        return sqrtPriceX96 >= MIN_SQRT_PRICE && sqrtPriceX96 <= MAX_SQRT_PRICE;
    }

    /// @notice CONC_BND_02: Tick bounds
    function property_CONC_BND_02_tick_bounds() public view returns (bool) {
        (, int24 tick,,) = pool.slot0();
        return tick >= MIN_TICK && tick <= MAX_TICK;
    }

    /// @notice CONC_DIR_02: Fee growth monotonicity (GPOST)
    function _checkFeeGrowthGPOST() internal {
        gte(_after.feeGrowthGlobal0X128, _before.feeGrowthGlobal0X128, "CONC_DIR_02_FEE0");
        gte(_after.feeGrowthGlobal1X128, _before.feeGrowthGlobal1X128, "CONC_DIR_02_FEE1");
    }

    /// @notice CONC_ACC_01: No free tokens from swap roundtrip
    function property_CONC_ACC_01_no_free_tokens() public returns (bool) {
        // After swap A->B and B->A, user should have <= original A
        return ghost_tokenAAfterRoundtrip <= ghost_tokenABeforeRoundtrip;
    }
}
```

### 10.4 Rebasing Token

```solidity
/// @title Rebasing Token Invariants
abstract contract RebasingTokenInvariants is Properties {

    /// @notice REBASE_DIR_01: Credits per token only decreases (rebase up)
    function property_REBASE_DIR_01_cpt_monotonic() public returns (bool) {
        return _after.creditsPerToken <= _before.creditsPerToken;
    }

    /// @notice REBASE_ACC_01: Supply consistency
    function property_REBASE_ACC_01_supply() public view returns (bool) {
        uint256 rebasingSupply = (token.rebasingCredits() * 1e18) / token.creditsPerToken();
        uint256 nonRebasingSupply = token.nonRebasingSupply();
        return token.totalSupply() == rebasingSupply + nonRebasingSupply;
    }

    /// @notice REBASE_ACC_02: Opt-out balance preservation
    function property_REBASE_ACC_02_optout_balance() public view returns (bool) {
        for (uint256 i; i < nonRebasingAccounts.length; i++) {
            address account = nonRebasingAccounts[i];
            // Non-rebasing accounts preserve exact balance
            if (token.balanceOf(account) != storedBalance[account]) {
                return false;
            }
        }
        return true;
    }
}
```

### 10.5 ERC4626 Vault (Comprehensive)

```solidity
/// @title ERC4626 Vault Invariants
abstract contract VaultInvariants is Properties {

    /// @notice V_ORC_01-06: Non-revert functions
    function property_V_ORC_01_asset_no_revert() public view returns (bool) {
        try vault.asset() returns (address) { return true; } catch { return false; }
    }

    function property_V_ORC_02_totalAssets_no_revert() public view returns (bool) {
        try vault.totalAssets() returns (uint256) { return true; } catch { return false; }
    }

    function property_V_ORC_03_maxDeposit_no_revert() public view returns (bool) {
        try vault.maxDeposit(address(this)) returns (uint256) { return true; } catch { return false; }
    }

    /// @notice V_DIR_01: Roundtrip loss direction
    function property_V_DIR_01_redeem_deposit() public returns (bool) {
        uint256 assets = 1e18;
        uint256 shares = vault.previewDeposit(assets);
        uint256 assetsBack = vault.previewRedeem(shares);
        return assetsBack <= assets;
    }

    /// @notice V_ACC_01: Preview accuracy (favors vault)
    function property_V_ACC_01_preview_deposit() public returns (bool) {
        uint256 assets = 1e18;
        uint256 previewShares = vault.previewDeposit(assets);

        vm.prank(currentActor);
        uint256 actualShares = vault.deposit(assets, currentActor);

        return previewShares <= actualShares;
    }
}
```

### 10.6 Governance Protocol

```solidity
/// @title Governance Invariants
abstract contract GovernanceInvariants is Properties {

    /// @notice GOV_DIR_01: Action counter monotonicity
    function property_GOV_DIR_01_action_counter() public returns (bool) {
        return _after.actionCount >= _before.actionCount;
    }

    /// @notice GOV_STM_01: Terminal states are immutable
    function property_GOV_STM_01_terminal_states() public view returns (bool) {
        for (uint256 i; i < actions.length; i++) {
            ActionState prev = previousActionStates[i];
            ActionState curr = core.getActionState(i);

            if (prev == ActionState.Executed || prev == ActionState.Canceled) {
                if (curr != prev) return false; // Terminal states immutable
            }
        }
        return true;
    }

    /// @notice GOV_TMP_01: Timelock enforcement
    function property_GOV_TMP_01_timelock() public view returns (bool) {
        for (uint256 i; i < actions.length; i++) {
            Action memory action = core.getAction(i);
            if (action.executionTime != 0) {
                // Execution time must be within allowed range
                if (action.executionTime < action.creationTime + core.minDelay()) {
                    return false;
                }
            }
        }
        return true;
    }
}
```

### 10.7 Streaming Payments

```solidity
/// @title Streaming Payment Invariants
abstract contract StreamingInvariants is Properties {

    /// @notice STRM_ACC_01: Balance ordering
    function property_STRM_ACC_01_balance_ordering() public view returns (bool) {
        for (uint256 i; i < streamIds.length; i++) {
            uint256 id = streamIds[i];
            uint256 deposited = stream.getDepositedAmount(id);
            uint256 streamed = stream.streamedAmountOf(id);
            uint256 withdrawable = stream.withdrawableAmountOf(id);
            uint256 withdrawn = stream.getWithdrawnAmount(id);

            // deposited >= streamed >= withdrawable >= withdrawn
            if (deposited < streamed) return false;
            if (streamed < withdrawable) return false;
            if (withdrawable < withdrawn) return false;
        }
        return true;
    }

    /// @notice STRM_TMP_01: Time ordering
    function property_STRM_TMP_01_time_order() public view returns (bool) {
        for (uint256 i; i < streamIds.length; i++) {
            uint256 id = streamIds[i];
            uint256 start = stream.getStartTime(id);
            uint256 cliff = stream.getCliffTime(id);
            uint256 end = stream.getEndTime(id);

            if (!(start <= cliff && cliff <= end)) return false;
        }
        return true;
    }

    /// @notice STRM_ACC_02: Net flow rate sum (continuous streaming)
    function property_STRM_ACC_02_net_flow_sum() public view returns (bool) {
        int96 netFlowRateSum = 0;
        for (uint256 i; i < accounts.length; i++) {
            netFlowRateSum += superToken.getNetFlowRate(accounts[i]);
        }
        return netFlowRateSum == 0; // Closed system
    }
}
```

### 10.8 Wrapped Native Token

```solidity
/// @title Wrapped Token Invariants
abstract contract WrappedTokenInvariants is Properties {

    /// @notice WRAP_ACC_01: ETH conservation
    function property_WRAP_ACC_01_eth_conservation() public view returns (bool) {
        // >= because ETH can be force-pushed
        return address(weth).balance >= weth.totalSupply();
    }

    /// @notice WRAP_ACC_02: Ghost balance tracking
    function property_WRAP_ACC_02_ghost_balance() public view returns (bool) {
        return ghost_totalDeposited - ghost_totalWithdrawn == weth.totalSupply();
    }

    /// @notice WRAP_DIR_01: Deposit increases supply (HSPOST)
    function _checkDepositHSPOST(uint256 value) internal {
        eq(_after.totalSupply, _before.totalSupply + value, "WRAP_DIR_01");
    }

    /// @notice WRAP_DIR_02: Withdraw decreases supply (HSPOST)
    function _checkWithdrawHSPOST(uint256 amount) internal {
        eq(_after.totalSupply, _before.totalSupply - amount, "WRAP_DIR_02");
    }
}
```

### 10.9 Vesting/Escrow

```solidity
/// @title Vesting Invariants
abstract contract VestingInvariants is Properties {

    /// @notice VEST_TMP_01: Time ordering
    function property_VEST_TMP_01_time_order() public view returns (bool) {
        for (uint256 id = 1; id <= vest.ids(); id++) {
            (address usr, uint48 bgn, uint48 clf, uint48 fin,,) = vest.awards(id);
            if (usr == address(0)) continue;
            if (!(bgn <= clf && clf <= fin)) return false;
        }
        return true;
    }

    /// @notice VEST_BND_01: Received never exceeds total
    function property_VEST_BND_01_received_bounds() public view returns (bool) {
        for (uint256 id = 1; id <= vest.ids(); id++) {
            (,,,, uint128 tot, uint128 rxd) = vest.awards(id);
            if (rxd > tot) return false;
        }
        return true;
    }

    /// @notice VEST_STM_01: Claim idempotence
    function property_VEST_STM_01_claim_idempotent() public returns (bool) {
        // Claiming twice should not double-pay
        uint256 balanceBefore = token.balanceOf(recipient);
        vest.vest(awardId);
        uint256 balanceAfterFirst = token.balanceOf(recipient);
        vest.vest(awardId);
        uint256 balanceAfterSecond = token.balanceOf(recipient);

        return balanceAfterSecond == balanceAfterFirst;
    }
}
```

### 10.10 Data Structures (Heaps/Linked Lists)

```solidity
/// @title Data Structure Invariants
abstract contract DataStructureInvariants is Properties {

    /// @notice DS_STM_01: Heap parent property
    function property_DS_STM_01_heap_parent() public view returns (bool) {
        for (uint256 i = 1; i < heap.length; i++) {
            uint256 parentIdx = (i - 1) / 2;
            if (heap[parentIdx].priority < heap[i].priority) {
                return false;
            }
        }
        return true;
    }

    /// @notice DS_STM_02: Doubly-linked list pointers
    function property_DS_STM_02_dll_pointers() public view returns (bool) {
        address current = dll.head;
        while (current != address(0)) {
            address next = dll.next[current];
            if (next != address(0)) {
                if (dll.prev[next] != current) return false;
            }
            current = next;
        }
        return true;
    }

    /// @notice DS_ACC_01: DLL length consistency
    function property_DS_ACC_01_dll_length() public view returns (bool) {
        uint256 count;
        address current = dll.head;
        while (current != address(0)) {
            count++;
            current = dll.next[current];
        }
        return count == dll.length;
    }
}
```

---

# Part IV: Advanced Topics

## 11. Advanced Implementation Patterns

### 11.1 Shadow Accounting Pattern

**Purpose:** Detect exploitation of gas-optimized indirect accounting.

```solidity
/// @title Shadow Accounting - Parallel State Verification
abstract contract ShadowAccounting is Setup {
    // Shadow state mirrors actual protocol accounting
    mapping(address => mapping(address => int256)) public shadowDeltas;
    mapping(bytes32 => uint256) public shadowPoolLiquidity;

    function _updateShadowState(address actor, address currency, int256 delta) internal {
        shadowDeltas[actor][currency] += delta;
    }

    function _verifyShadowVsActual() internal view {
        for (uint256 i = 0; i < actors.length; i++) {
            int256 shadowDelta = shadowDeltas[actors[i]][currency];
            int256 actualDelta = protocol.currencyDelta(actors[i], currency);
            assert(shadowDelta == actualDelta);
        }
    }
}
```

### 11.2 Tolerance-Based Assertions

**Purpose:** Handle precision loss in fixed-point arithmetic.

```solidity
/// @title Tolerance-Based Assertions
abstract contract ToleranceAsserts is Asserts {

    // Relative tolerance (percentage-based)
    function assertApproxEqRel(uint256 a, uint256 b, uint256 maxPercentDelta, string memory id) internal {
        if (b == 0) { t(a == 0, id); return; }
        uint256 delta = a > b ? a - b : b - a;
        uint256 percentDelta = (delta * 1e18) / b;
        t(percentDelta <= maxPercentDelta, id);
    }

    // Absolute tolerance (wei-based)
    function assertApproxEqAbs(uint256 a, uint256 b, uint256 maxDelta, string memory id) internal {
        uint256 delta = a > b ? a - b : b - a;
        t(delta <= maxDelta, id);
    }

    // Combined: relative + absolute (recommended for fixed-point math)
    function assertWithinDiff(uint256 a, uint256 b, uint256 scale, string memory id) internal {
        uint256 delta = a > b ? a - b : b - a;
        uint256 relativeComponent = (a + b) / 1e9;
        uint256 absoluteComponent = scale > 1e12 ? scale : 1e12;
        t(delta <= relativeComponent + absoluteComponent, id);
    }
}
```

### 11.3 Scenario-Based Weight Adjustment

**Purpose:** Different test scenarios for different protocol states.

```solidity
/// @title Scenario-Based Testing
contract NormalOperationsScenario is BaseInvariants {
    function setUp() public override {
        super.setUp();
        // Normal scenario weights
        handler.setSelectorWeight("deposit", 3000);
        handler.setSelectorWeight("withdraw", 2000);
        handler.setSelectorWeight("borrow", 2500);
        handler.setSelectorWeight("triggerDefault", 0);  // DISABLED
    }
}

contract DefaultScenario is BaseInvariants {
    function setUp() public override {
        super.setUp();
        // Default scenario - enable liquidations
        handler.setSelectorWeight("deposit", 500);
        handler.setSelectorWeight("triggerDefault", 2000);  // ENABLED
    }
    // Exclude: INVARIANT_G (unrealizedLosses == 0) - not valid here
}
```

### 11.4 Dual-Mode Fuzzer Compatibility

**Purpose:** Tests run on both Echidna and Foundry.

```solidity
/// @title Dual-Mode Compatibility
contract DualModeTests is Test {

    function invariant_supply_equals_balances() external returns (bool) {
        uint256 sum;
        for (uint256 i; i < actors.length; i++) {
            sum += token.balanceOf(actors[i]);
        }
        // Foundry assertion
        assertEq(token.totalSupply(), sum, "Supply mismatch");
        // Echidna compatibility
        return !failed();
    }
}

// Echidna wrapper
contract EchidnaWrapper is DualModeTests {
    function echidna_supply_equals_balances() public returns (bool) {
        return invariant_supply_equals_balances();
    }
}
```

### 11.5 Multi-Vault Handler Architecture

**Purpose:** Testing multi-vault systems with graduated complexity.

```solidity
/// @title Multi-Vault Handler Architecture
enum VaultType { Simple, SimpleBorrowable, RegularBorrowable }

abstract contract BaseHandler {
    mapping(address => uint256) ghost_sumSharesBalances;
    address[] public vaults;

    function _getRandomSupportedVault(uint256 seed, VaultType minType)
        internal view returns (address)
    {
        uint256 range = (vaults.length - 1) - uint256(minType) + 1;
        return vaults[uint256(minType) + (seed % range)];
    }
}

// Handler hierarchy
contract VaultSimpleHandler is BaseHandler {
    // ERC4626 operations
}

contract VaultBorrowableHandler is VaultSimpleHandler {
    // + borrow, repay operations
}
```

### 11.6 Monotonic Timestamp Modifier

**Purpose:** Handle backward time warp issues in Medusa.

```solidity
/// @title Monotonic Timestamp Pattern
abstract contract MonotonicTime {
    modifier monotonicTimestamp(address vault) {
        uint256 lastUpdate = IVault(vault).getLastInterestUpdate();
        if (block.timestamp < lastUpdate) {
            vm.warp(lastUpdate);
        }
        _;
    }
}
```

---

## 12. Academic Research Integration

### 12.1 Machine Unauditable Bugs (MUBs)

Recent research (FSE 2024) identifies that **over 80% of exploitable bugs are "Machine Unauditable"**:

**Categories:**
1. **Logic Errors** - Code doesn't match intended behavior
2. **Semantic Bugs** - Correct syntax but incorrect meaning
3. **Context-dependent** - Only exploitable in specific transaction contexts

**Mitigation:** Use multimodal analysis (code + transactions + docs)

### 12.2 LLM-Driven Property Generation

**PropertyGPT (NDSS 2025):** GPT-4 with RAG for automatic specification generation
**SMARTINV (IEEE S&P 2024):** Multimodal learning - discovered 119 zero-day bugs
**FLAMES (2025):** Fill-in-the-middle training for invariant regeneration

### 12.3 Trace2Inv Categories

1. Access Control
2. Time Lock
3. Gas Control
4. Re-entrancy
5. Oracle
6. Money Flow
7. MappingUpperBound (MU)
8. CallValueUpperBound (CVU)

---

## 13. Naming Conventions

### 13.1 Convention Comparison

| Style | Pattern | Example | Best For |
|-------|---------|---------|----------|
| **Chimera (Recommended)** | `property_<descriptive_name>()` | `property_supply_equals_balances()` | General use |
| **Echidna Native** | `echidna_<propertyName>()` | `echidna_solvency()` | Echidna-only |
| **Foundry Native** | `invariant_<PropertyName>()` | `invariant_SupplyEqBalances()` | Foundry-only |
| **Category-ID** | `{CATEGORY}-{NUMBER}` | `ACC-01`, `COL-03` | Large suites |
| **Module-ID** | `{MODULE}_{NUMBER}` | `POOL_03`, `VAULT_12` | Component-based |
| **Component-Letter** | `assert_{component}_invariant_{letter}` | `assert_pool_invariant_A` | Hierarchical |
| **Category-Letter** | `assert_INV_[CATEGORY]_[LETTER]` | `assert_INV_CORE_A` | Formal verification |

### 13.2 Operator Encoding

| Encoding | Meaning | Example |
|----------|---------|---------|
| `Gte` | >= | `invariant_DepositedAmountGteStreamedAmount` |
| `Gt` | > | `invariant_EndTimeGtStartTime` |
| `Lte` | <= | `invariant_FeeRateLteMax` |
| `Eq` | == | `invariant_SumEqTotal` |
| `NotZero` | != 0 | `invariant_TotalSupplyNotZero` |

### 13.3 Recommended Universal Format

```
{PROTOCOL}_{MODULE}_{TYPE}_{ID}

PROTOCOL: 2-5 letter code for your protocol
MODULE: Component (POOL, VAULT, GOV, ORACLE, SWAP, CDP, CREDIT)
TYPE: INV, GPOST, HSPOST, PRE
ID: Number or letter (01, A)

Examples:
- LEND_POOL_INV_01      (Lending pool invariant)
- DEX_SWAP_GPOST_A      (DEX swap global postcondition)
- CDP_VAULT_HSPOST_03   (CDP vault handler postcondition)
- STRM_STREAM_INV_02    (Streaming stream invariant)
```

---

# Part V: Reference

## 14. Quality Checklist

### 14.1 Pre-Implementation Checklist

- [ ] Protocol type identified
- [ ] State variables inventoried
- [ ] 10 essential invariants documented
- [ ] Properties prioritized by severity
- [ ] Naming convention established
- [ ] File structure created (Chimera standard)

### 14.2 Implementation Checklist

- [ ] Setup.sol with actors and protocol deployment
- [ ] Before/After hooks implemented
- [ ] Ghost variable tracking (if needed)
- [ ] Input clamping/bounding added
- [ ] Each property has unique ID
- [ ] Each property has description string
- [ ] Error taxonomy defined
- [ ] PROPERTIES.md created and updated

### 14.3 Validation Checklist

- [ ] Echidna/Medusa runs without false positives
- [ ] Foundry invariant tests pass
- [ ] Coverage report reviewed
- [ ] Corpus saved for regression
- [ ] Found issues documented in trophies/
- [ ] CryticToFoundry reproduction tests created

### 14.4 Documentation Status Icons

| Status | Meaning |
|--------|---------|
| ⬜ | Proposed but not implemented |
| 🔨 | Implementation in progress |
| ✅ | Implemented and passing |
| ❌ | Implemented, failing (known issue) |
| 🏆 | Found real bug |

---

## 15. Appendices

### 15.1 Chimera Assertion Helpers

```solidity
// Chimera t() function - logs property ID on failure
t(condition, "PROPERTY_ID");

// Chimera comparison helpers
eq(a, b, "ID");   // a == b
neq(a, b, "ID");  // a != b
lt(a, b, "ID");   // a < b
lte(a, b, "ID");  // a <= b
gt(a, b, "ID");   // a > b
gte(a, b, "ID");  // a >= b
```

### 15.2 Common Assertion Functions (Foundry)

```solidity
assertEq(a, b, "message");
assertApproxEqAbs(a, b, tolerance, "message");
assertApproxEqRel(a, b, percentTolerance, "message");
assertLt(a, b, "a < b");
assertLte(a, b, "a <= b");
assertGt(a, b, "a > b");
assertGte(a, b, "a >= b");
assertTrue(condition, "message");
assertFalse(condition, "message");
```

### 15.3 Input Bounding Patterns

```solidity
// Bound to range
amount = _bound(amount, MIN, MAX);

// Modulo for actor selection
actor = actors[index % actors.length];

// Clamp to valid enum
status = Status(uint8(value) % uint8(type(Status).max));

// Avoid dust
if (amount < MIN_AMOUNT) amount = MIN_AMOUNT;
```

### 15.4 References

**Academic Papers**
- SMARTINV: Multimodal Learning for Invariant Inference (IEEE S&P 2024)
- Demystifying Invariant Effectiveness (FSE 2024)
- PropertyGPT: LLM-driven Verification (NDSS 2025)

**Documentation**
- Trail of Bits Building Secure Contracts: https://secure-contracts.com/
- Certora Documentation: https://docs.certora.com/
- Foundry Book: https://book.getfoundry.sh/
- Chimera: https://github.com/Recon-Fuzz/chimera

**Tools**
- Echidna: https://github.com/crytic/echidna
- Medusa: https://github.com/crytic/medusa
- Foundry: https://github.com/foundry-rs/foundry

---

# Appendix A: Additional Implementation Patterns (Advanced)

> **Status:** These patterns are extracted from production fuzzing campaigns and adapted for Chimera compatibility. They represent advanced techniques for specific use cases.

## A.1 Handler Separation Pattern

**Purpose:** Bias fuzzer toward creation operations by using separate handler contracts.

**Source:** Sablier V2

```solidity
/// @title Handler Separation - Fuzzer Biasing via Separate Handlers
/// @notice Registering multiple handlers increases certain operation frequencies

// File: handlers/StreamLifecycleHandler.sol
contract StreamLifecycleHandler is BaseHandler {

    function handler_cancel(uint256 streamSeed) external {
        uint256 streamId = _getStreamId(streamSeed);
        __before();

        vm.prank(currentActor);
        try lockup.cancel(streamId) {
            __after();
            // HSPOST: Stream status updated
            t(lockup.statusOf(streamId) == Status.CANCELED, "STRM_STM_CANCEL");
        } catch {}
    }

    function handler_withdraw(uint256 streamSeed, uint256 amount) external {
        uint256 streamId = _getStreamId(streamSeed);
        amount = _bound(amount, 1, lockup.withdrawableAmountOf(streamId));

        __before();
        vm.prank(currentActor);
        try lockup.withdraw(streamId, currentActor, amount) {
            __after();
            gte(_before.streamBalance, _after.streamBalance, "STRM_DIR_WITHDRAW");
        } catch {}
    }
}

// File: handlers/StreamCreateHandler.sol
// Separate handler = doubled creation frequency
contract StreamCreateHandler is BaseHandler {

    uint256 constant MAX_STREAM_COUNT = 100;

    function handler_createWithDurations(
        uint128 totalAmount,
        uint40 cliffDuration,
        uint40 totalDuration
    ) external {
        if (streamStore.lastStreamId() >= MAX_STREAM_COUNT) return;

        totalAmount = uint128(_bound(totalAmount, MIN_AMOUNT, MAX_AMOUNT));
        cliffDuration = uint40(_bound(cliffDuration, 1 days, 365 days));
        totalDuration = uint40(_bound(totalDuration, cliffDuration + 1, 4 * 365 days));

        __before();
        vm.prank(currentActor);

        uint256 streamId = lockup.createWithDurations(
            CreateParams({
                sender: currentActor,
                recipient: _getRecipient(),
                totalAmount: totalAmount,
                asset: address(token),
                cancelable: true,
                durations: Durations(cliffDuration, totalDuration)
            })
        );

        __after();
        streamStore.pushStreamId(streamId);

        // HSPOST: Stream created correctly
        eq(_after.streamCount, _before.streamCount + 1, "STRM_ACC_CREATE");
    }
}
```

**Chimera Configuration:**
```yaml
# Register both handlers to double create operation frequency
targetContracts:
  - StreamLifecycleHandler
  - StreamCreateHandler
```

---

## A.2 Two-Level Weighted Distribution

**Purpose:** Fine-grained control over action probability at handler and action level.

**Source:** Maple Finance

```solidity
/// @title Two-Level Weighted Distribution
/// @notice Handler selection (Level 1) + Action selection (Level 2)

abstract contract WeightedDistribution is Setup {

    uint256 constant HANDLER_WEIGHTS_RANGE = 100;
    uint256 constant ACTION_WEIGHTS_RANGE = 10_000;

    mapping(bytes4 => uint256) public actionWeights;
    uint256 public totalActionWeight;

    function setSelectorWeight(string memory sig, uint256 weight) external {
        bytes4 selector = bytes4(keccak256(bytes(sig)));
        totalActionWeight = totalActionWeight - actionWeights[selector] + weight;
        actionWeights[selector] = weight;
    }

    function _dispatchWeighted(uint256 seed) internal {
        require(totalActionWeight == ACTION_WEIGHTS_RANGE, "Weights must sum to 10000");

        uint256 roll = seed % ACTION_WEIGHTS_RANGE;
        uint256 cumulative;

        // Iterate through registered actions
        for (uint256 i; i < registeredSelectors.length; i++) {
            cumulative += actionWeights[registeredSelectors[i]];
            if (roll < cumulative) {
                _executeAction(registeredSelectors[i], seed);
                return;
            }
        }
    }
}

// Usage: Scenario-specific weights
contract NormalScenarioHandler is WeightedDistribution {

    constructor() {
        // Normal operations - no defaults
        setSelectorWeight("handler_deposit(uint256,uint8)", 3000);
        setSelectorWeight("handler_withdraw(uint256,uint8)", 2000);
        setSelectorWeight("handler_borrow(uint256,uint8)", 2500);
        setSelectorWeight("handler_repay(uint256,uint8)", 2000);
        setSelectorWeight("handler_triggerDefault(uint256)", 0);     // DISABLED
        setSelectorWeight("handler_warpTime(uint256)", 500);
    }
}

contract DefaultScenarioHandler is WeightedDistribution {

    constructor() {
        // Default scenario - enable liquidations
        setSelectorWeight("handler_deposit(uint256,uint8)", 500);
        setSelectorWeight("handler_triggerDefault(uint256)", 2000);  // ENABLED
        setSelectorWeight("handler_liquidate(uint256,uint8)", 2500);
        setSelectorWeight("handler_warpTime(uint256)", 5000);
    }
}
```

---

## A.3 Call Instrumentation Pattern

**Purpose:** Track function call distribution for coverage analysis.

**Source:** Sablier V2

```solidity
/// @title Call Instrumentation - Distribution Tracking
/// @notice Track call counts per handler function for analysis

abstract contract CallInstrumentation is Setup {

    mapping(string => uint256) public callCounts;
    uint256 public totalCalls;
    string[] public trackedFunctions;

    modifier instrument(string memory functionName) {
        if (callCounts[functionName] == 0) {
            trackedFunctions.push(functionName);
        }
        callCounts[functionName]++;
        totalCalls++;
        _;
    }

    function handler_withdraw(uint256 streamId, uint256 amount)
        external
        instrument("withdraw")
    {
        // Handler logic
    }

    function handler_cancel(uint256 streamId)
        external
        instrument("cancel")
    {
        // Handler logic
    }

    /// @notice Get call distribution after fuzzing campaign
    function getCallDistribution() external view returns (
        string[] memory functions,
        uint256[] memory counts,
        uint256[] memory percentages
    ) {
        uint256 len = trackedFunctions.length;
        functions = new string[](len);
        counts = new uint256[](len);
        percentages = new uint256[](len);

        for (uint256 i; i < len; i++) {
            functions[i] = trackedFunctions[i];
            counts[i] = callCounts[trackedFunctions[i]];
            percentages[i] = totalCalls > 0 ? (counts[i] * 10000) / totalCalls : 0;
        }
    }
}
```

---

## A.4 Callback-Based Action Dispatch

**Purpose:** Deferred execution via callback enumeration for complex multi-step operations.

**Source:** Uniswap V4

```solidity
/// @title Callback-Based Action Dispatch
/// @notice Queue actions then execute in batch (useful for flash accounting)

enum ActionType {
    MINT,
    BURN,
    SWAP,
    DONATE,
    MODIFY_LIQUIDITY,
    TAKE,
    SETTLE,
    SYNC
}

contract ActionDispatcher is TargetFunctions {

    ActionType[] public queuedActions;
    bytes[] public queuedParams;

    function addSwap(bool zeroForOne, int256 amountSpecified, uint160 sqrtPriceLimit) external {
        queuedActions.push(ActionType.SWAP);
        queuedParams.push(abi.encode(zeroForOne, amountSpecified, sqrtPriceLimit));
    }

    function addModifyLiquidity(int24 tickLower, int24 tickUpper, int256 liquidityDelta) external {
        queuedActions.push(ActionType.MODIFY_LIQUIDITY);
        queuedParams.push(abi.encode(tickLower, tickUpper, liquidityDelta));
    }

    function addSettle() external {
        queuedActions.push(ActionType.SETTLE);
        queuedParams.push("");
    }

    function handler_runActions() external {
        __before();

        for (uint256 i; i < queuedActions.length; i++) {
            _dispatch(queuedActions[i], queuedParams[i]);
        }

        __after();
        _checkPostconditions();

        // Clear queue
        delete queuedActions;
        delete queuedParams;
    }

    function _dispatch(ActionType action, bytes memory params) internal {
        if (action == ActionType.SWAP) {
            (bool zeroForOne, int256 amount, uint160 limit) =
                abi.decode(params, (bool, int256, uint160));
            pool.swap(zeroForOne, amount, limit);
        } else if (action == ActionType.MODIFY_LIQUIDITY) {
            (int24 lower, int24 upper, int256 delta) =
                abi.decode(params, (int24, int24, int256));
            pool.modifyLiquidity(lower, upper, delta);
        } else if (action == ActionType.SETTLE) {
            pool.settle();
        }
        // ... other actions
    }
}
```

---

## A.5 Shortcut Composition Pattern

**Purpose:** Pre-built action sequences for realistic composite operations.

**Source:** Uniswap V4

```solidity
/// @title Shortcut Composition - Realistic Action Sequences
/// @notice Accelerate fuzzer exploration of deeper states

contract ShortcutHandlers is ActionDispatcher {

    /// @notice Initialize pool + add liquidity in single call
    function handler_shortcut_initializeAndAddLiquidity(
        uint256 sqrtPriceSeed,
        int24 tickLower,
        int24 tickUpper,
        uint256 liquiditySeed
    ) external {
        uint160 sqrtPrice = uint160(_bound(sqrtPriceSeed, MIN_SQRT_PRICE, MAX_SQRT_PRICE));
        int256 liquidityDelta = int256(_bound(liquiditySeed, MIN_LIQUIDITY, MAX_LIQUIDITY));

        tickLower = _boundTick(tickLower);
        tickUpper = _boundTick(tickUpper);
        if (tickLower >= tickUpper) tickUpper = tickLower + TICK_SPACING;

        __before();

        pool.initialize(sqrtPrice);
        pool.modifyLiquidity(tickLower, tickUpper, liquidityDelta);

        __after();

        // HSPOST: Pool initialized with liquidity
        t(_after.liquidity > 0, "POOL_INIT_LIQ");
    }

    /// @notice Bidirectional swap (detect free token extraction)
    function handler_shortcut_swapRoundtrip(
        int256 amountSpecified,
        uint160 sqrtPriceLimitSeed
    ) external {
        amountSpecified = int256(_bound(uint256(amountSpecified), MIN_SWAP, MAX_SWAP));

        __before();
        uint256 token0Before = token0.balanceOf(currentActor);

        // Swap A -> B
        pool.swap(true, amountSpecified, MIN_SQRT_PRICE + 1);

        // Swap B -> A (reverse)
        pool.swap(false, -amountSpecified, MAX_SQRT_PRICE - 1);

        __after();
        uint256 token0After = token0.balanceOf(currentActor);

        // HSPOST: No free tokens from roundtrip
        lte(token0After, token0Before, "CONC_ACC_NO_FREE_TOKENS");
    }

    /// @notice Edge case: Pool at overflow boundary
    function handler_shortcut_targetedOverflowBoundary() external {
        __before();

        pool.initialize(MAX_SQRT_PRICE - 1);
        pool.modifyLiquidity(MAX_TICK - TICK_SPACING, MAX_TICK, type(int128).max);

        __after();

        // HSPOST: Still within bounds
        t(_after.sqrtPriceX96 <= MAX_SQRT_PRICE, "CONC_BND_OVERFLOW");
    }
}
```

---

## A.6 Pure Math Library Testing

**Purpose:** Test mathematical libraries in isolation with focused invariants.

**Source:** Algebra Protocol

```solidity
/// @title Pure Math Library Testing Pattern
/// @notice Isolated math testing before full system integration

contract MathLibraryProperties is Asserts {

    /// @notice MATH_DIR_01: Rounding - roundUp >= roundDown always
    function property_MATH_DIR_01_rounding_direction(
        uint160 sqrtP,
        uint160 sqrtQ,
        uint128 liquidity
    ) public pure returns (bool) {
        if (sqrtP == 0 || sqrtQ == 0) return true;
        if (sqrtP < sqrtQ) (sqrtP, sqrtQ) = (sqrtQ, sqrtP);

        uint256 amountDown = TokenDeltaMath.getToken0Delta(sqrtQ, sqrtP, liquidity, false);
        uint256 amountUp = TokenDeltaMath.getToken0Delta(sqrtQ, sqrtP, liquidity, true);

        return amountDown <= amountUp && (amountUp - amountDown) < 2;
    }

    /// @notice MATH_DIR_02: Signed delta sign matches liquidity direction
    function property_MATH_DIR_02_signed_delta_direction(
        uint160 sqrtP,
        uint160 sqrtQ,
        int128 liquidity
    ) public pure returns (bool) {
        if (sqrtP == 0 || sqrtQ == 0) return true;

        int256 amount0 = TokenDeltaMath.getToken0Delta(sqrtQ, sqrtP, liquidity);

        if (liquidity < 0) return amount0 <= 0;
        if (liquidity > 0 && sqrtP != sqrtQ) return amount0 > 0;
        if (liquidity == 0) return amount0 == 0;

        return true;
    }

    /// @notice MATH_ACC_01: In-range positions need at least one token
    function property_MATH_ACC_01_inrange_requires_tokens(
        uint160 sqrtLower,
        uint160 sqrtCurrent,
        uint160 sqrtUpper,
        int128 liquidity
    ) public pure returns (bool) {
        if (sqrtLower == 0 || sqrtLower >= sqrtUpper) return true;
        if (sqrtCurrent < sqrtLower || sqrtCurrent > sqrtUpper) return true;
        if (liquidity <= 0) return true;

        int256 amount0 = TokenDeltaMath.getToken0Delta(sqrtCurrent, sqrtUpper, liquidity);
        int256 amount1 = TokenDeltaMath.getToken1Delta(sqrtLower, sqrtCurrent, liquidity);

        return amount0 > 0 || amount1 > 0;
    }
}
```

---

## A.7 Tick-Price Round-Trip Testing

**Purpose:** Verify bidirectional conversion consistency in concentrated liquidity.

**Source:** Algebra/Uniswap

```solidity
/// @title Tick-Price Consistency Testing
/// @notice Verify tick <-> sqrtPrice conversions are consistent

contract TickMathProperties is Asserts {

    /// @notice TICK_DIR_01: Sqrt ratios strictly increase with tick
    function property_TICK_DIR_01_monotonicity(int24 tick) public pure returns (bool) {
        if (tick <= TickMath.MIN_TICK || tick >= TickMath.MAX_TICK) return true;

        uint160 ratio = TickMath.getSqrtRatioAtTick(tick);
        uint160 ratioPrev = TickMath.getSqrtRatioAtTick(tick - 1);
        uint160 ratioNext = TickMath.getSqrtRatioAtTick(tick + 1);

        return ratioPrev < ratio && ratio < ratioNext;
    }

    /// @notice TICK_BND_01: Sqrt ratio within valid bounds
    function property_TICK_BND_01_sqrt_bounds(int24 tick) public pure returns (bool) {
        if (tick < TickMath.MIN_TICK || tick > TickMath.MAX_TICK) return true;

        uint160 ratio = TickMath.getSqrtRatioAtTick(tick);

        return ratio >= TickMath.MIN_SQRT_RATIO && ratio <= TickMath.MAX_SQRT_RATIO;
    }

    /// @notice TICK_ACC_01: Round-trip consistency - ratio bounded by tick and tick+1
    function property_TICK_ACC_01_roundtrip(uint160 ratio) public pure returns (bool) {
        if (ratio < TickMath.MIN_SQRT_RATIO || ratio >= TickMath.MAX_SQRT_RATIO) return true;

        int24 tick = TickMath.getTickAtSqrtRatio(ratio);

        uint160 lowerBound = TickMath.getSqrtRatioAtTick(tick);
        uint160 upperBound = TickMath.getSqrtRatioAtTick(tick + 1);

        return ratio >= lowerBound && ratio < upperBound;
    }
}
```

---

## A.8 Hierarchical Bitmap Toggle Testing

**Purpose:** Test multi-layer bitmap structures with reversibility checks.

**Source:** Algebra TickTree

```solidity
/// @title TickTree Bitmap Testing Pattern
/// @notice Test hierarchical bitmap for tick lookup

contract TickTreeProperties is Setup, Asserts {

    using TickTree for mapping(int16 => uint256);

    uint32 private tickTreeRoot;
    mapping(int16 => uint256) private tickSecondLayer;
    mapping(int16 => uint256) private tickBitmap;

    /// @notice DS_STM_01: Toggle is reversible - double toggle restores state
    function property_DS_STM_01_toggle_reversible(int24 tick) public returns (bool) {
        tick = _boundTick(tick);

        // Capture before state
        uint256 wordBefore = _getWord(tick);
        uint256 secondLayerBefore = _getSecondLayerWord(tick);
        uint32 rootBefore = tickTreeRoot;

        // First toggle
        tickTreeRoot = tickBitmap.toggleTick(tickSecondLayer, tickTreeRoot, tick);

        // State must change
        if (_getWord(tick) == wordBefore) return false;

        // Second toggle (undo)
        tickTreeRoot = tickBitmap.toggleTick(tickSecondLayer, tickTreeRoot, tick);

        // State must restore
        return _getWord(tick) == wordBefore &&
               _getSecondLayerWord(tick) == secondLayerBefore &&
               tickTreeRoot == rootBefore;
    }

    /// @notice DS_ACC_01: No tick collisions in bitmap representation
    function property_DS_ACC_01_no_collisions(int24 tick0, int24 tick1) public pure returns (bool) {
        tick0 = _boundTick(tick0);
        tick1 = _boundTick(tick1);

        if (tick0 == tick1) return true;

        (int16 wordIndex0, uint8 bitIndex0) = _getPositionInBitmap(tick0);
        (int16 wordIndex1, uint8 bitIndex1) = _getPositionInBitmap(tick1);

        if (wordIndex0 == wordIndex1) {
            return bitIndex0 != bitIndex1;
        }
        return true;
    }

    function _boundTick(int24 tick) internal pure returns (int24) {
        return int24(_bound(int256(tick), TickMath.MIN_TICK, TickMath.MAX_TICK));
    }
}
```

---

## A.9 Actor Proxy Mechanism

**Purpose:** Isolate fuzzer calls through proxy contracts for clean actor management.

**Source:** Euler EVC

```solidity
/// @title Actor Proxy Pattern
/// @notice Proxy contracts isolate test actors from fuzzer context

contract Actor {
    address public immutable owner;

    constructor(address[] memory tokens, address[] memory vaults) {
        owner = msg.sender;

        // Pre-approve all tokens and vaults
        for (uint256 i; i < tokens.length; i++) {
            IERC20(tokens[i]).approve(msg.sender, type(uint256).max);
            for (uint256 j; j < vaults.length; j++) {
                IERC20(tokens[i]).approve(vaults[j], type(uint256).max);
            }
        }
    }

    function proxy(address target, bytes calldata data)
        external
        payable
        returns (bool success, bytes memory returnData)
    {
        require(msg.sender == owner, "only owner");
        (success, returnData) = target.call{value: msg.value}(data);
    }

    receive() external payable {}
}

abstract contract ActorManager is Setup {

    mapping(uint256 => Actor) public actors;
    uint256 public actorCount;
    Actor internal currentActorProxy;

    function _createActor() internal returns (Actor) {
        Actor actor = new Actor(tokens, vaults);
        actors[actorCount++] = actor;

        // Fund actor
        for (uint256 i; i < tokens.length; i++) {
            deal(tokens[i], address(actor), INITIAL_BALANCE);
        }

        return actor;
    }

    modifier withActor(uint256 actorSeed) {
        currentActorProxy = actors[actorSeed % actorCount];
        _;
        currentActorProxy = Actor(payable(address(0)));
    }

    function _proxyCall(address target, bytes memory data) internal returns (bool, bytes memory) {
        return currentActorProxy.proxy(target, data);
    }
}

// Usage in handler
contract VaultHandler is ActorManager, BeforeAfter, Asserts {

    function handler_deposit(uint256 amount, uint256 vaultSeed, uint256 actorSeed)
        external
        withActor(actorSeed)
    {
        address vault = _getVault(vaultSeed);
        amount = _bound(amount, MIN_AMOUNT, MAX_AMOUNT);

        __before();

        (bool success,) = _proxyCall(
            vault,
            abi.encodeCall(IERC4626.deposit, (amount, address(currentActorProxy)))
        );

        if (success) {
            __after();
            // Update ghost state
            ghost_deposits[vault][address(currentActorProxy)] += amount;

            // HSPOST
            gte(_after.shares, _before.shares, "VAULT_DIR_DEPOSIT");
        }
    }
}
```

---

## A.10 Net Flow Rate Conservation

**Purpose:** Verify streaming payment systems maintain flow rate balance.

**Source:** Superfluid

```solidity
/// @title Net Flow Rate Conservation
/// @notice Sum of all flow rates must equal zero (closed economic system)

contract StreamingFlowProperties is Properties {

    ISuperToken public superToken;
    address[] public streamAccounts;

    // Ghost tracking
    bool public liquidationFailed;
    uint256 public expectedTotalSupply;

    /// @notice STRM_ACC_01: Net flow rate sum is zero
    function property_STRM_ACC_01_net_flow_zero() public view returns (bool) {
        int96 netFlowSum;

        for (uint256 i; i < streamAccounts.length; i++) {
            netFlowSum += superToken.getNetFlowRate(streamAccounts[i]);
        }

        return netFlowSum == 0;
    }

    /// @notice STRM_ACC_02: Total supply conservation through upgrades/downgrades
    function property_STRM_ACC_02_supply_conservation() public view returns (bool) {
        return superToken.totalSupply() == expectedTotalSupply;
    }

    /// @notice STRM_ORC_01: Valid liquidation never reverts
    function property_STRM_ORC_01_liquidation_liveness() public view returns (bool) {
        return !liquidationFailed;
    }

    function handler_createFlow(uint8 senderSeed, uint8 receiverSeed, int96 flowRate) external {
        address sender = streamAccounts[senderSeed % streamAccounts.length];
        address receiver = streamAccounts[receiverSeed % streamAccounts.length];
        if (sender == receiver) return;

        flowRate = int96(_bound(uint256(uint96(flowRate)), MIN_FLOW, MAX_FLOW));

        __before();

        vm.prank(sender);
        try superToken.createFlow(receiver, flowRate) {
            __after();
        } catch {}
    }

    function handler_liquidate(uint8 senderSeed, uint8 receiverSeed) external {
        address sender = streamAccounts[senderSeed % streamAccounts.length];
        address receiver = streamAccounts[receiverSeed % streamAccounts.length];

        // Check preconditions
        int96 flowRate = superToken.getFlowRate(sender, receiver);
        bool flowExists = flowRate > 0;

        (int256 availableBalance,,,) = superToken.realtimeBalanceOfNow(sender);
        bool isCritical = availableBalance < 0;

        bool shouldSucceed = flowExists && isCritical;

        __before();

        try superToken.liquidate(sender, receiver) {
            __after();
        } catch {
            // If valid liquidation failed, flag it
            if (shouldSucceed) {
                liquidationFailed = true;
            }
        }
    }
}
```

---

## A.11 Cross-Language Testing Bridge

**Purpose:** Test Vyper contracts using Solidity fuzzing harnesses.

**Source:** snekmate

```solidity
/// @title Cross-Language Testing Bridge
/// @notice Deploy and test Vyper contracts through Solidity harnesses

import {VyperDeployer} from "./utils/VyperDeployer.sol";
import {ITokenMock} from "./interfaces/ITokenMock.sol";

contract VyperERC20Properties is Properties {

    VyperDeployer constant VYPER_DEPLOYER = VyperDeployer(address(0x1234));
    ITokenMock public token;

    string constant NAME = "TestToken";
    string constant SYMBOL = "TT";
    uint8 constant DECIMALS = 18;
    uint256 constant INITIAL_SUPPLY = 1_000_000e18;

    function setup() internal override {
        super.setup();

        // Deploy Vyper contract through bridge
        bytes memory args = abi.encode(NAME, SYMBOL, DECIMALS, INITIAL_SUPPLY, NAME, "1");

        token = ITokenMock(
            VYPER_DEPLOYER.deployContract("src/tokens/", "ERC20", args)
        );

        // Distribute to actors
        for (uint256 i; i < actors.length; i++) {
            vm.prank(address(token));
            token.transfer(actors[i], INITIAL_SUPPLY / actors.length);
        }
    }

    /// @notice ERC20_ACC_01: Total supply equals sum of balances
    function property_ERC20_ACC_01_supply_sum() public view returns (bool) {
        uint256 sum;
        for (uint256 i; i < actors.length; i++) {
            sum += token.balanceOf(actors[i]);
        }
        sum += token.balanceOf(address(this));
        return token.totalSupply() == sum;
    }

    /// @notice ERC20_DIR_01: Transfer conservation
    function property_ERC20_DIR_01_transfer_conservation(
        uint8 fromSeed,
        uint8 toSeed,
        uint256 amount
    ) public returns (bool) {
        address from = actors[fromSeed % actors.length];
        address to = actors[toSeed % actors.length];
        if (from == to) return true;

        amount = _bound(amount, 0, token.balanceOf(from));

        uint256 fromBefore = token.balanceOf(from);
        uint256 toBefore = token.balanceOf(to);

        vm.prank(from);
        try token.transfer(to, amount) returns (bool success) {
            if (!success) return true;

            uint256 fromAfter = token.balanceOf(from);
            uint256 toAfter = token.balanceOf(to);

            return fromBefore - fromAfter == toAfter - toBefore;
        } catch {
            return true;
        }
    }
}
```

**Echidna Configuration for Cross-Language:**
```yaml
testMode: assertion
allContracts: true
allowFFI: true  # Required for VyperDeployer
deployer: "0x10000"
sender: ["0x10000", "0x20000", "0x30000"]
filterFunctions:
  - "VyperDeployer.deployContract"  # Blacklist during fuzzing
```

---

## A.12 Error Taxonomy Pattern

**Purpose:** Enumerate valid exceptions vs unexpected reverts.

**Source:** Multiple campaigns

```solidity
/// @title Error Taxonomy - Specific Exception Validation
/// @notice Only allow documented exceptions, flag unknown errors

abstract contract ErrorTaxonomy is Asserts {

    // Known valid exceptions (computed at compile time)
    bytes4 constant ERR_INSUFFICIENT_BALANCE = bytes4(keccak256("InsufficientBalance()"));
    bytes4 constant ERR_INVALID_AMOUNT = bytes4(keccak256("InvalidAmount()"));
    bytes4 constant ERR_UNAUTHORIZED = bytes4(keccak256("Unauthorized()"));
    bytes4 constant ERR_UNHEALTHY = bytes4(keccak256("PositionUnhealthy()"));
    bytes4 constant ERR_PAUSED = bytes4(keccak256("Paused()"));
    bytes4 constant ERR_OVERFLOW = bytes4(keccak256("Overflow()"));

    // Track unexpected errors
    bytes4 public lastUnexpectedError;
    bool public hasUnexpectedError;

    function _isExpectedError(bytes4 selector) internal pure returns (bool) {
        return selector == ERR_INSUFFICIENT_BALANCE ||
               selector == ERR_INVALID_AMOUNT ||
               selector == ERR_UNAUTHORIZED ||
               selector == ERR_UNHEALTHY ||
               selector == ERR_PAUSED ||
               selector == ERR_OVERFLOW;
    }

    function _handleRevert(bytes memory reason) internal {
        if (reason.length < 4) {
            // Empty revert or panic
            hasUnexpectedError = true;
            return;
        }

        bytes4 selector;
        assembly {
            selector := mload(add(reason, 32))
        }

        if (!_isExpectedError(selector)) {
            lastUnexpectedError = selector;
            hasUnexpectedError = true;
        }
    }

    /// @notice ERR_ORC_01: No unexpected errors occurred
    function property_ERR_ORC_01_no_unexpected_errors() public view returns (bool) {
        return !hasUnexpectedError;
    }
}

// Usage in handler
contract ProtocolHandler is ErrorTaxonomy, BeforeAfter {

    function handler_borrow(uint256 amount, uint8 actorSeed) external {
        address actor = _selectActor(actorSeed);
        amount = _bound(amount, MIN_AMOUNT, MAX_AMOUNT);

        __before();

        vm.prank(actor);
        try protocol.borrow(amount) {
            __after();
            _checkSuccessPostconditions();
        } catch (bytes memory reason) {
            _handleRevert(reason);
        }
    }
}
```

---

## A.13 Precondition-Action-Postcondition (PAP) Pattern

**Purpose:** Standardized handler structure for all Chimera handlers.

**Source:** Multiple campaigns (formalized pattern)

```solidity
/// @title PAP Pattern - Standard Handler Structure
/// @notice Consistent structure: Validate → Snapshot → Execute → Verify

abstract contract PAPHandler is BeforeAfter, Asserts {

    /// @notice Standard handler template
    function handler_template(uint256 param, uint8 actorSeed) external {
        // ═══════════════════════════════════════════════════════════
        // PHASE 1: PRECONDITIONS - Validate and constrain inputs
        // ═══════════════════════════════════════════════════════════
        address actor = _selectActor(actorSeed);
        param = _bound(param, MIN_PARAM, MAX_PARAM);

        // Skip if preconditions not met (soft fail)
        if (!_meetsPreconditions(actor, param)) return;

        // ═══════════════════════════════════════════════════════════
        // PHASE 2: STATE SNAPSHOT - Capture before state
        // ═══════════════════════════════════════════════════════════
        __before();

        // ═══════════════════════════════════════════════════════════
        // PHASE 3: ACTION - Execute the operation
        // ═══════════════════════════════════════════════════════════
        vm.prank(actor);
        try protocol.action(param) {
            // ═══════════════════════════════════════════════════════
            // PHASE 4: POSTCONDITIONS - Verify state changes
            // ═══════════════════════════════════════════════════════
            __after();
            _checkHandlerPostconditions(param);
            _updateGhostState(actor, param);

        } catch (bytes memory reason) {
            _handleExpectedFailure(reason);
        }
    }

    function _meetsPreconditions(address actor, uint256 param) internal view virtual returns (bool);
    function _checkHandlerPostconditions(uint256 param) internal virtual;
    function _updateGhostState(address actor, uint256 param) internal virtual;
    function _handleExpectedFailure(bytes memory reason) internal virtual;
}

// Concrete implementation example
contract LendingHandler is PAPHandler {

    function handler_deposit(uint256 amount, uint8 actorSeed) external {
        // PHASE 1: Preconditions
        address actor = _selectActor(actorSeed);
        amount = _bound(amount, MIN_DEPOSIT, MAX_DEPOSIT);

        if (token.balanceOf(actor) < amount) return;
        if (pool.isPaused()) return;

        // PHASE 2: Snapshot
        __before();

        // PHASE 3: Action
        vm.prank(actor);
        try pool.deposit(amount, actor) returns (uint256 shares) {
            // PHASE 4: Postconditions
            __after();

            // HSPOST: Balance increased
            gte(_after.userBalance, _before.userBalance, "LEND_DIR_DEPOSIT_BAL");

            // HSPOST: Shares received
            gt(shares, 0, "LEND_ACC_DEPOSIT_SHARES");

            // HSPOST: Supply increased
            eq(_after.totalSupply, _before.totalSupply + shares, "LEND_ACC_DEPOSIT_SUPPLY");

            // Update ghost state
            ghost_totalDeposits[actor] += amount;
            ghost_totalShares[actor] += shares;

        } catch (bytes memory reason) {
            _handleRevert(reason);
        }
    }

    function _meetsPreconditions(address actor, uint256 param) internal view override returns (bool) {
        return token.balanceOf(actor) >= param && !pool.isPaused();
    }

    function _checkHandlerPostconditions(uint256 param) internal override {
        // Implemented inline in handler
    }

    function _updateGhostState(address actor, uint256 param) internal override {
        // Implemented inline in handler
    }

    function _handleExpectedFailure(bytes memory reason) internal override {
        _handleRevert(reason);
    }
}
```

---

## A.14 Price Movement Bounds Testing

**Purpose:** Verify swap price movement stays within expected bounds.

**Source:** Algebra Protocol

```solidity
/// @title Price Movement Bounds Pattern
/// @notice Verify swap price movement direction and limits

contract PriceMovementProperties is Asserts {

    /// @notice PRICE_DIR_01: Price movement direction matches swap direction
    function property_PRICE_DIR_01_movement_direction(
        uint160 sqrtPriceStart,
        uint160 sqrtPriceTarget,
        uint128 liquidity,
        int256 amountSpecified,
        uint24 feePips
    ) public pure returns (bool) {
        if (sqrtPriceStart == 0 || sqrtPriceTarget == 0) return true;
        if (feePips >= 1e6) return true; // Fee must be < 100%

        (uint160 sqrtPriceResult,,,) = PriceMovementMath.movePriceTowardsTarget(
            sqrtPriceStart, sqrtPriceTarget, liquidity, amountSpecified, feePips
        );

        // Price must move toward target (or stay if at target)
        if (sqrtPriceTarget <= sqrtPriceStart) {
            return sqrtPriceResult <= sqrtPriceStart && sqrtPriceResult >= sqrtPriceTarget;
        } else {
            return sqrtPriceResult >= sqrtPriceStart && sqrtPriceResult <= sqrtPriceTarget;
        }
    }

    /// @notice PRICE_BND_01: No movement when already at target
    function property_PRICE_BND_01_no_move_at_target(
        uint160 sqrtPrice,
        uint128 liquidity,
        int256 amountSpecified,
        uint24 feePips
    ) public pure returns (bool) {
        if (sqrtPrice == 0 || feePips >= 1e6) return true;

        (uint160 sqrtPriceResult, uint256 amountIn, uint256 amountOut, uint256 feeAmount) =
            PriceMovementMath.movePriceTowardsTarget(
                sqrtPrice, sqrtPrice, liquidity, amountSpecified, feePips
            );

        return sqrtPriceResult == sqrtPrice &&
               amountIn == 0 &&
               amountOut == 0 &&
               feeAmount == 0;
    }

    /// @notice PRICE_ACC_01: Full amount consumed when not reaching target
    function property_PRICE_ACC_01_full_consumption(
        uint160 sqrtPriceStart,
        uint160 sqrtPriceTarget,
        uint128 liquidity,
        int256 amountSpecified,
        uint24 feePips
    ) public pure returns (bool) {
        if (sqrtPriceStart == 0 || sqrtPriceTarget == 0) return true;
        if (sqrtPriceStart == sqrtPriceTarget) return true;
        if (feePips >= 1e6) return true;

        (uint160 sqrtPriceResult, uint256 amountIn, uint256 amountOut, uint256 feeAmount) =
            PriceMovementMath.movePriceTowardsTarget(
                sqrtPriceStart, sqrtPriceTarget, liquidity, amountSpecified, feePips
            );

        // If didn't reach target, must have consumed all input
        if (sqrtPriceResult != sqrtPriceTarget) {
            if (amountSpecified < 0) {
                return amountOut == uint256(-amountSpecified);
            } else {
                return amountIn + feeAmount == uint256(amountSpecified);
            }
        }

        return true;
    }
}
```

---

## A.15 Subscription Payment Testing

**Purpose:** Test recurring payment systems with time-based constraints.

**Source:** BastionWallet

```solidity
/// @title Subscription Payment Invariants
/// @notice Access control and temporal constraints for recurring payments

contract SubscriptionProperties is Setup, Asserts {

    ISubExecutor public subExecutor;
    address public owner;
    address public unauthorized;

    // Subscription params
    uint256 constant VALID_AFTER = 100;
    uint256 constant VALID_UNTIL = 1000;
    uint256 constant PAYMENT_INTERVAL = 50;

    /// @notice SUB_ACL_01: Owner can create subscriptions
    function property_SUB_ACL_01_owner_creates() public returns (bool) {
        vm.prank(owner);
        try subExecutor.createSubscription(
            subscriber, token, amount, PAYMENT_INTERVAL, VALID_UNTIL
        ) {
            return true;
        } catch {
            return false; // Owner should always succeed
        }
    }

    /// @notice SUB_ACL_02: Unauthorized cannot create
    function property_SUB_ACL_02_unauthorized_blocked() public returns (bool) {
        vm.prank(unauthorized);
        try subExecutor.createSubscription(
            subscriber, token, amount, PAYMENT_INTERVAL, VALID_UNTIL
        ) {
            return false; // Should have reverted
        } catch {
            return true; // Expected revert
        }
    }

    /// @notice SUB_TMP_01: Payment only valid within window
    function handler_testPaymentWindow(uint256 timestamp) external {
        timestamp = _bound(timestamp, 0, 2000);

        // Create subscription
        vm.prank(owner);
        uint256 subId = subExecutor.createSubscription(
            subscriber, token, amount, PAYMENT_INTERVAL, VALID_UNTIL
        );

        vm.warp(timestamp);

        bool canProcess = subExecutor.canProcessPayment(subId);

        if (timestamp < VALID_AFTER) {
            // Before window - should fail
            t(!canProcess, "SUB_TMP_01_BEFORE");
        } else if (timestamp > VALID_UNTIL) {
            // After expiry - should fail
            t(!canProcess, "SUB_TMP_01_AFTER");
        } else {
            // Within window - check interval
            uint256 lastPayment = subExecutor.lastPaymentTime(subId);
            if (timestamp < lastPayment + PAYMENT_INTERVAL) {
                t(!canProcess, "SUB_TMP_01_INTERVAL");
            }
        }
    }

    /// @notice SUB_TMP_02: Payment interval enforced
    function handler_testPaymentInterval(uint256 timeDelta) external {
        timeDelta = _bound(timeDelta, 1, 200);

        // Setup and first payment
        vm.prank(owner);
        uint256 subId = subExecutor.createSubscription(
            subscriber, token, amount, PAYMENT_INTERVAL, VALID_UNTIL
        );

        vm.warp(VALID_AFTER + 1);
        subExecutor.processPayment(subId);
        uint256 firstPaymentTime = block.timestamp;

        // Try second payment after timeDelta
        vm.warp(firstPaymentTime + timeDelta);

        bool canProcess = subExecutor.canProcessPayment(subId);

        if (timeDelta < PAYMENT_INTERVAL) {
            t(!canProcess, "SUB_TMP_02_TOO_EARLY");
        } else {
            t(canProcess, "SUB_TMP_02_SHOULD_PROCESS");
        }
    }
}
```

---

*These patterns are provided for reference and may require adaptation for specific protocol requirements. Always validate patterns against your protocol's specific invariants and constraints.*

---

## Framework Summary Statistics

### Campaigns Analyzed: 60

### Most Valuable Invariants (by bug-finding rate)

1. **Sum Equality** - `totalSupply == Σ balances` (15+ campaigns)
2. **Solvency** - `actual >= virtual balance` (10+ campaigns)
3. **Monotonicity** - `index only increases` (8+ campaigns)
4. **State Machine** - Valid transitions only (6+ campaigns)
5. **Roundtrip Loss** - `redeem(deposit(x)) <= x` (5+ campaigns)

### Key Implementation Patterns

1. BeforeAfter state snapshots
2. Ghost variable tracking
3. Handler separation by domain
4. Multi-actor fuzzing
5. Tolerance-based assertions
6. Error taxonomy validation
7. Scenario-based weight adjustment
8. Dual-mode (Echidna/Foundry) compatibility

---

**Document Version:** 4.1 (Extended)
**Last Updated:** January 2026
**Campaigns Analyzed:** 60 (100% Complete)
**Framework:** Chimera-Compatible
**Appendix Patterns:** 15 Advanced Implementation Patterns

---

*This framework is designed to be a living document. Update and extend as new patterns emerge from the security community.*
