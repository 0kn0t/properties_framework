# Structured Data Format for Smart Contract Properties

## Version 2.0 (FINAL) | Schema Definition for Property Representation

**Purpose:** Machine-readable, tool-agnostic property representation
**Last Updated:** January 2026

---

## Table of Contents

1. [Overview](#1-overview)
2. [JSON Schema Definition](#2-json-schema-definition)
3. [Field Reference](#3-field-reference)
4. [Property Examples by Category](#4-property-examples-by-category)
5. [Collection Format](#5-collection-format)
6. [Code Generation Templates](#6-code-generation-templates)
7. [Validation Rules](#7-validation-rules)

---

## 1. Overview

This document defines a structured data format for representing smart contract properties/invariants. The format is designed to be:

- **Machine-readable** for code generation and AI-based detection
- **Human-readable** for documentation and review
- **Tool-agnostic** for use with Echidna, Medusa, Foundry, and Certora
- **Chimera-compatible** for the Recon fuzzing framework

### Format Options

| Format | Use Case | Benefits |
|--------|----------|----------|
| JSON | Tool integration, API | Strict schema, easy parsing |
| YAML | Human editing | Readable, comments allowed |
| Markdown | Documentation | Visual, linkable |

---

## 2. JSON Schema Definition

### 2.1 Property Schema (v2.0)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.com/property-schema-v2.json",
  "title": "Smart Contract Property",
  "type": "object",
  "required": ["id", "name", "category", "type", "description", "assertion"],
  "properties": {
    "id": {
      "type": "string",
      "description": "Unique identifier (e.g., AAVE_POOL_INV_01)",
      "pattern": "^[A-Z][A-Z0-9_-]*$"
    },
    "name": {
      "type": "string",
      "description": "Human-readable name"
    },
    "category": {
      "type": "string",
      "enum": [
        "ACC", "COL", "STM", "BND", "DIR",
        "TMP", "ERC", "ORC", "ACL", "OTH"
      ],
      "description": "Primary category code"
    },
    "subcategory": {
      "type": "string",
      "enum": [
        "SUM", "BAL", "CON",
        "RAT", "LIQ",
        "TRN", "EXC",
        "CAP", "MIN", "RNG",
        "OPS", "DEL",
        "MON", "RES",
        "20", "4626", "7540",
        "REL", "FLB",
        "ROL", "STA"
      ],
      "description": "Subcategory within primary category"
    },
    "type": {
      "type": "string",
      "enum": ["INV", "GPOST", "HSPOST", "PRE"],
      "description": "When the property is checked"
    },
    "description": {
      "type": "string",
      "description": "Detailed explanation of the property"
    },
    "specification": {
      "type": "string",
      "description": "Formal/mathematical specification"
    },
    "assertion": {
      "$ref": "#/$defs/assertion"
    },
    "variables": {
      "$ref": "#/$defs/variables"
    },
    "scope": {
      "$ref": "#/$defs/scope"
    },
    "conditions": {
      "$ref": "#/$defs/conditions"
    },
    "severity": {
      "type": "string",
      "enum": ["critical", "high", "medium", "low", "informational"]
    },
    "implementation": {
      "$ref": "#/$defs/implementation"
    },
    "references": {
      "type": "array",
      "items": { "$ref": "#/$defs/reference" }
    },
    "tags": {
      "type": "array",
      "items": { "type": "string" }
    },
    "status": {
      "type": "string",
      "enum": ["proposed", "implemented", "tested", "verified", "deprecated"]
    },
    "metadata": {
      "$ref": "#/$defs/metadata"
    }
  },
  "$defs": {
    "assertion": {
      "type": "object",
      "required": ["operator"],
      "properties": {
        "operator": {
          "type": "string",
          "enum": ["eq", "neq", "lt", "lte", "gt", "gte", "approx_eq", "true", "false", "no_revert", "reverts"]
        },
        "left": {
          "type": "string",
          "description": "Left side of comparison"
        },
        "right": {
          "type": "string",
          "description": "Right side of comparison"
        },
        "condition": {
          "type": "string",
          "description": "Boolean condition for true/false assertions"
        },
        "tolerance": {
          "type": "object",
          "properties": {
            "absolute": { "type": "string" },
            "relative": { "type": "string" },
            "formula": { "type": "string" }
          }
        }
      }
    },
    "variables": {
      "type": "object",
      "properties": {
        "before": {
          "type": "array",
          "items": { "type": "string" },
          "description": "State captured before action"
        },
        "after": {
          "type": "array",
          "items": { "type": "string" },
          "description": "State captured after action"
        },
        "global": {
          "type": "array",
          "items": { "type": "string" },
          "description": "Global/storage variables"
        },
        "ghost": {
          "type": "array",
          "items": { "type": "string" },
          "description": "Ghost variables for tracking"
        }
      }
    },
    "scope": {
      "type": "object",
      "properties": {
        "contracts": {
          "type": "array",
          "items": { "type": "string" }
        },
        "functions": {
          "type": "array",
          "items": { "type": "string" }
        },
        "actions": {
          "type": "array",
          "items": { "type": "string" }
        }
      }
    },
    "conditions": {
      "type": "object",
      "properties": {
        "preconditions": {
          "type": "array",
          "items": { "type": "string" }
        },
        "mode": {
          "type": "string",
          "enum": ["normal", "recovery", "paused", "all"]
        }
      }
    },
    "implementation": {
      "type": "object",
      "properties": {
        "contract": { "type": "string" },
        "function": { "type": "string" },
        "line": { "type": "integer" },
        "tool": {
          "type": "string",
          "enum": ["echidna", "medusa", "foundry", "certora", "chimera"]
        }
      }
    },
    "reference": {
      "type": "object",
      "properties": {
        "type": { "type": "string" },
        "url": { "type": "string" },
        "description": { "type": "string" }
      }
    },
    "metadata": {
      "type": "object",
      "properties": {
        "author": { "type": "string" },
        "created": { "type": "string", "format": "date" },
        "modified": { "type": "string", "format": "date" },
        "version": { "type": "string" },
        "campaign": { "type": "string" }
      }
    }
  }
}
```

---

## 3. Field Reference

### 3.1 Required Fields

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `id` | string | Unique identifier | `"AAVE_POOL_INV_01"` |
| `name` | string | Human-readable name | `"Supply-Balance Equality"` |
| `category` | enum | Primary category code | `"ACC"` |
| `type` | enum | Verification timing | `"INV"` |
| `description` | string | What the property checks | `"Total supply equals..."` |
| `assertion` | object | The actual assertion | See below |

### 3.2 Category Codes

| Code | Full Name | Description |
|------|-----------|-------------|
| `ACC` | Accounting | Sum equality, balance consistency, conservation |
| `COL` | Collateralization | Health ratios, liquidation triggers |
| `STM` | State Machine | Valid transitions, state exclusivity |
| `BND` | Boundary | Caps, minimums, range constraints |
| `DIR` | Directional | Operation direction, delta consistency |
| `TMP` | Temporal | Monotonicity, time restrictions |
| `ERC` | ERC Compliance | Token/vault standard compliance |
| `ORC` | Oracle | Price feed reliability, fallback logic |
| `ACL` | Access Control | Role-based, state-based permissions |
| `OTH` | Other | Protocol-specific properties |

### 3.3 Type Codes

| Code | Full Name | When Checked | Chimera Pattern |
|------|-----------|--------------|-----------------|
| `INV` | Invariant | Between all actions | `property_xxx()` |
| `GPOST` | Global Postcondition | After any action | `__after()` hook |
| `HSPOST` | Handler-Specific Postcondition | After specific action | In handler |
| `PRE` | Precondition | Before action | `require()` |

### 3.4 Assertion Operators

| Operator | Meaning | Solidity | Chimera |
|----------|---------|----------|---------|
| `eq` | Equal | `a == b` | `eq(a, b, "ID")` |
| `neq` | Not equal | `a != b` | `neq(a, b, "ID")` |
| `lt` | Less than | `a < b` | `lt(a, b, "ID")` |
| `lte` | Less than or equal | `a <= b` | `lte(a, b, "ID")` |
| `gt` | Greater than | `a > b` | `gt(a, b, "ID")` |
| `gte` | Greater than or equal | `a >= b` | `gte(a, b, "ID")` |
| `approx_eq` | Approximately equal | `|a - b| <= tol` | `assertApproxEqAbs` |
| `true` | Condition is true | `condition == true` | `t(cond, "ID")` |
| `false` | Condition is false | `condition == false` | `t(!cond, "ID")` |
| `no_revert` | Must not revert | `try {} catch {}` | Try-catch |
| `reverts` | Must revert | Expect failure | Catch required |

### 3.5 Severity Levels

| Level | Definition | Category Examples |
|-------|------------|-------------------|
| `critical` | Violation = fund loss | ACC-SUM, COL-RAT |
| `high` | Violation = potential fund loss | BND-CAP, STM-TRN |
| `medium` | Violation = protocol malfunction | TMP-MON, DIR-OPS |
| `low` | Violation = minor inconsistency | ERC (view functions) |
| `informational` | Best practice | Documentation |

---

## 4. Property Examples by Category

### 4.1 ACC: Accounting - Sum Equality

```json
{
  "id": "AAVE_POOL_ACC_01",
  "name": "aToken Supply-Balance Equality",
  "category": "ACC",
  "subcategory": "SUM",
  "type": "INV",
  "description": "The total supply of aTokens must equal the sum of all user balances",
  "specification": "aToken.totalSupply() == Σ aToken.balanceOf(user) ∀ user",
  "assertion": {
    "operator": "approx_eq",
    "left": "aToken.totalSupply()",
    "right": "sum(aToken.balanceOf(actor) for actor in actors)",
    "tolerance": {
      "formula": "actors.length * 2"
    }
  },
  "variables": {
    "global": ["aToken.totalSupply()", "actors[]"],
    "ghost": ["sumOfBalances"]
  },
  "scope": {
    "contracts": ["AToken", "Pool"],
    "functions": ["*"]
  },
  "severity": "critical",
  "implementation": {
    "contract": "AccountingProperties.sol",
    "function": "property_supply_equals_balances",
    "tool": "chimera"
  },
  "tags": ["accounting", "erc20", "supply", "balance"],
  "status": "implemented"
}
```

### 4.2 COL: Collateralization - Health Threshold

```json
{
  "id": "AAVE_POOL_COL_01",
  "name": "Health Factor Threshold",
  "category": "COL",
  "subcategory": "RAT",
  "type": "INV",
  "description": "All borrowers must maintain health factor >= 1.0",
  "specification": "∀ user with debt: healthFactor(user) >= 1e18",
  "assertion": {
    "operator": "gte",
    "left": "pool.healthFactor(user)",
    "right": "1e18"
  },
  "variables": {
    "global": ["actors[]"]
  },
  "scope": {
    "contracts": ["Pool"],
    "functions": ["*"]
  },
  "conditions": {
    "preconditions": ["pool.getUserDebt(user) > 0"]
  },
  "severity": "critical",
  "implementation": {
    "contract": "CollateralProperties.sol",
    "function": "property_health_maintained",
    "tool": "chimera"
  },
  "tags": ["health", "collateral", "lending"],
  "status": "implemented"
}
```

### 4.3 DIR: Directional - Swap Price Movement

```json
{
  "id": "UNI_SWAP_DIR_01",
  "name": "Swap Price Direction",
  "category": "DIR",
  "subcategory": "OPS",
  "type": "HSPOST",
  "description": "ZeroForOne swap must decrease sqrtPrice, OneForZero must increase",
  "specification": "zeroForOne ⟹ sqrtPrice_after ≤ sqrtPrice_before",
  "assertion": {
    "operator": "lte",
    "left": "_after.sqrtPrice",
    "right": "_before.sqrtPrice"
  },
  "variables": {
    "before": ["sqrtPrice", "zeroForOne"],
    "after": ["sqrtPrice"]
  },
  "scope": {
    "contracts": ["PoolManager"],
    "functions": ["swap"],
    "actions": ["swap"]
  },
  "conditions": {
    "preconditions": ["zeroForOne == true"]
  },
  "severity": "critical",
  "implementation": {
    "contract": "SwapProperties.sol",
    "function": "handler_swap",
    "tool": "chimera"
  },
  "tags": ["swap", "price", "amm", "directional"],
  "status": "implemented"
}
```

### 4.4 STM: State Machine - Valid Transitions

```json
{
  "id": "SABLIER_STREAM_STM_01",
  "name": "Valid Stream State Transitions",
  "category": "STM",
  "subcategory": "TRN",
  "type": "GPOST",
  "description": "Stream status can only transition through valid paths",
  "specification": "PENDING → {STREAMING, CANCELED}, STREAMING → {SETTLED, CANCELED}, SETTLED → {DEPLETED}",
  "assertion": {
    "operator": "true",
    "condition": "_isValidTransition(_before.status, _after.status)"
  },
  "variables": {
    "before": ["status"],
    "after": ["status"]
  },
  "scope": {
    "contracts": ["SablierLockup"],
    "functions": ["*"]
  },
  "severity": "high",
  "implementation": {
    "contract": "StateProperties.sol",
    "function": "_checkGlobalPostconditions",
    "tool": "chimera"
  },
  "tags": ["state", "lifecycle", "streaming"],
  "status": "implemented"
}
```

### 4.5 TMP: Temporal - Index Monotonicity

```json
{
  "id": "AAVE_POOL_TMP_01",
  "name": "Liquidity Index Monotonicity",
  "category": "TMP",
  "subcategory": "MON",
  "type": "GPOST",
  "description": "Liquidity index must never decrease",
  "specification": "liquidityIndex_after >= liquidityIndex_before",
  "assertion": {
    "operator": "gte",
    "left": "_after.liquidityIndex",
    "right": "_before.liquidityIndex"
  },
  "variables": {
    "before": ["liquidityIndex"],
    "after": ["liquidityIndex"]
  },
  "scope": {
    "contracts": ["Pool"],
    "functions": ["*"]
  },
  "severity": "high",
  "implementation": {
    "contract": "Properties.sol",
    "function": "_checkGlobalPostconditions",
    "tool": "chimera"
  },
  "tags": ["interest", "index", "monotonic"],
  "status": "implemented"
}
```

### 4.6 BND: Boundary - Supply Cap

```json
{
  "id": "AAVE_POOL_BND_01",
  "name": "Supply Cap Enforcement",
  "category": "BND",
  "subcategory": "CAP",
  "type": "INV",
  "description": "Total supply must never exceed the configured supply cap",
  "specification": "aToken.totalSupply() <= reserveConfig.supplyCap",
  "assertion": {
    "operator": "lte",
    "left": "aToken.totalSupply()",
    "right": "reserveConfig.supplyCap"
  },
  "variables": {
    "global": ["aToken.totalSupply()", "reserveConfig.supplyCap"]
  },
  "scope": {
    "contracts": ["Pool", "AToken"],
    "functions": ["deposit", "supply"]
  },
  "severity": "high",
  "implementation": {
    "contract": "BoundaryProperties.sol",
    "function": "property_supply_cap",
    "tool": "chimera"
  },
  "tags": ["cap", "supply", "limit"],
  "status": "implemented"
}
```

### 4.7 ERC: Compliance - ERC4626 Roundtrip

```json
{
  "id": "EULER_VAULT_ERC_01",
  "name": "Deposit-Redeem Roundtrip",
  "category": "ERC",
  "subcategory": "4626",
  "type": "INV",
  "description": "Redeeming shares from a deposit should return at most the deposited amount",
  "specification": "redeem(deposit(assets)) <= assets",
  "assertion": {
    "operator": "lte",
    "left": "assetsReturned",
    "right": "assetsDeposited"
  },
  "variables": {
    "before": ["assetsDeposited"],
    "after": ["sharesReceived", "assetsReturned"]
  },
  "scope": {
    "contracts": ["Vault"],
    "functions": ["deposit", "redeem"]
  },
  "severity": "high",
  "implementation": {
    "contract": "ERC4626Properties.sol",
    "function": "property_roundtrip_loss",
    "tool": "chimera"
  },
  "tags": ["erc4626", "vault", "roundtrip", "rounding"],
  "status": "implemented"
}
```

### 4.8 ORC: Oracle - Non-Revert

```json
{
  "id": "EBTC_ORACLE_ORC_01",
  "name": "Price Feed Liveness",
  "category": "ORC",
  "subcategory": "REL",
  "type": "INV",
  "description": "The price feed must never revert when queried",
  "specification": "priceFeed.fetchPrice() does not revert",
  "assertion": {
    "operator": "no_revert",
    "condition": "priceFeed.fetchPrice()"
  },
  "scope": {
    "contracts": ["PriceFeed"],
    "functions": ["fetchPrice"]
  },
  "severity": "critical",
  "implementation": {
    "contract": "OracleProperties.sol",
    "function": "property_price_feed_liveness",
    "tool": "chimera"
  },
  "tags": ["oracle", "price", "liveness"],
  "status": "implemented"
}
```

---

## 5. Collection Format

### 5.1 Property Collection Schema

```json
{
  "collection": {
    "name": "Aave V3 Invariant Suite",
    "version": "1.0.0",
    "protocol": "Aave",
    "protocolVersion": "3.3",
    "description": "Comprehensive invariant testing suite for Aave V3",
    "author": "Security Team",
    "created": "2026-01-01",
    "tool": "chimera",
    "license": "MIT"
  },
  "categories": [
    {
      "code": "ACC",
      "name": "Accounting",
      "description": "Fundamental balance and supply invariants",
      "properties": ["AAVE_POOL_ACC_01", "AAVE_POOL_ACC_02"]
    },
    {
      "code": "COL",
      "name": "Collateralization",
      "description": "Health factor and liquidation properties",
      "properties": ["AAVE_POOL_COL_01", "AAVE_POOL_COL_02"]
    }
  ],
  "properties": [
    { "/* property objects */" }
  ],
  "statistics": {
    "total": 25,
    "byCategory": {
      "ACC": 8,
      "COL": 5,
      "STM": 3,
      "BND": 4,
      "DIR": 2,
      "TMP": 2,
      "ORC": 1
    },
    "bySeverity": {
      "critical": 10,
      "high": 8,
      "medium": 5,
      "low": 2
    },
    "byStatus": {
      "implemented": 20,
      "tested": 15,
      "verified": 10
    }
  }
}
```

### 5.2 YAML Collection Format

```yaml
collection:
  name: Aave V3 Invariant Suite
  version: 1.0.0
  protocol: Aave
  protocolVersion: "3.3"
  tool: chimera

categories:
  - code: ACC
    name: Accounting
    properties:
      - AAVE_POOL_ACC_01
      - AAVE_POOL_ACC_02

properties:
  - id: AAVE_POOL_ACC_01
    name: aToken Supply-Balance Equality
    category: ACC
    subcategory: SUM
    type: INV
    description: >
      The total supply of aTokens must equal
      the sum of all user balances
    specification: aToken.totalSupply() == Σ balanceOf(user)
    assertion:
      operator: approx_eq
      left: aToken.totalSupply()
      right: sum(aToken.balanceOf(actor) for actor in actors)
      tolerance:
        formula: actors.length * 2
    severity: critical
    tags:
      - accounting
      - erc20
      - supply
    status: implemented
```

---

## 6. Code Generation Templates

### 6.1 Chimera Property Template

```solidity
/// @notice {description}
/// @dev Property ID: {id}
/// @custom:category {category}
/// @custom:subcategory {subcategory}
/// @custom:severity {severity}
function property_{id_lower}() public view returns (bool) {
    // Specification: {specification}
    {assertion_code}
}
```

**Generated Example:**
```solidity
/// @notice The total supply of aTokens must equal the sum of all user balances
/// @dev Property ID: AAVE_POOL_ACC_01
/// @custom:category ACC
/// @custom:subcategory SUM
/// @custom:severity critical
function property_aave_pool_acc_01() public view returns (bool) {
    // Specification: aToken.totalSupply() == Σ balanceOf(user)
    uint256 sum;
    for (uint256 i = 0; i < actors.length; i++) {
        sum += aToken.balanceOf(actors[i]);
    }
    return _approxEq(aToken.totalSupply(), sum, actors.length * 2);
}
```

### 6.2 Echidna Property Template

```solidity
/// @notice {description}
function echidna_{id_lower}() public returns (bool) {
    // {specification}
    {assertion_code}
    return true;
}
```

### 6.3 Foundry Invariant Template

```solidity
/// @notice {description}
function invariant_{id_lower}() public {
    // {specification}
    {assertion_code}
}
```

### 6.4 GPOST Template (Before/After)

```solidity
function _check_{id}() internal {
    // {description}
    // Specification: {specification}
    {operator}(
        {left},
        {right},
        "{id}"
    );
}

function _checkGlobalPostconditions() internal override {
    super._checkGlobalPostconditions();
    _check_{id}();
}
```

### 6.5 HSPOST Template (Handler)

```solidity
function handler_{action}(uint256 param) external {
    __before();

    // Execute action
    {action_code}

    __after();

    // HSPOST: {description}
    // Specification: {specification}
    {operator}(
        {left},
        {right},
        "{id}"
    );
}
```

---

## 7. Validation Rules

### 7.1 Required Field Validation

```json
{
  "rules": [
    {
      "field": "id",
      "rule": "Must match pattern ^[A-Z][A-Z0-9_-]*$",
      "example": "AAVE_POOL_INV_01"
    },
    {
      "field": "category",
      "rule": "Must be one of: ACC, COL, STM, BND, DIR, TMP, ERC, ORC, ACL, OTH"
    },
    {
      "field": "type",
      "rule": "Must be one of: INV, GPOST, HSPOST, PRE"
    },
    {
      "field": "assertion.operator",
      "rule": "Must be one of: eq, neq, lt, lte, gt, gte, approx_eq, true, false, no_revert, reverts"
    },
    {
      "field": "severity",
      "rule": "Must be one of: critical, high, medium, low, informational"
    }
  ]
}
```

### 7.2 Consistency Rules

| Rule | Description | Validation |
|------|-------------|------------|
| ID Uniqueness | All IDs must be unique within collection | Check for duplicates |
| Category Match | Subcategory must be valid for category | Reference table |
| Variables Required | Before/after variables required for GPOST/HSPOST | Check type |
| Scope Required | Handler-specific properties need function scope | Check HSPOST |
| Tolerance for Approx | Tolerance required when operator is `approx_eq` | Check tolerance field |

### 7.3 Completeness Score

```json
{
  "completeness": {
    "required_fields": 6,
    "optional_recommended": [
      "specification",
      "variables",
      "scope",
      "severity",
      "implementation",
      "tags"
    ],
    "scoring": {
      "all_required": 60,
      "plus_specification": 70,
      "plus_variables": 75,
      "plus_scope": 80,
      "plus_severity": 85,
      "plus_implementation": 95,
      "plus_tags": 100
    }
  }
}
```

---

## Summary

### Key Features

| Feature | Description |
|---------|-------------|
| **Category System** | 10 categories with subcategories for precise classification |
| **Type System** | INV, GPOST, HSPOST, PRE for verification timing |
| **Assertion Operators** | 11 operators covering all comparison types |
| **Variable Tracking** | Before/after/global/ghost variable support |
| **Code Generation** | Templates for Chimera, Echidna, Foundry |
| **Collection Format** | Organize properties into documented suites |

### Cross-References

| Document | Purpose |
|----------|---------|
| `01_PROPERTY_CLASSIFICATION_TAXONOMY.md` | Category definitions, pattern detection |
| `02_PROPERTY_SCHEMA.md` | This document - structured output format |
| `03_COMPREHENSIVE_FRAMEWORK.md` | Implementation guidance, templates |

---

**Document Version:** 2.0 (FINAL)
**Last Updated:** January 2026
**Schema Version:** v2.0
