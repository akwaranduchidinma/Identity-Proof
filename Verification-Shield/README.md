# Decentralized Identity Verification & Anti-Sybil Defense Protocol

A comprehensive blockchain-based identity verification system built on Stacks that prevents Sybil attacks through cryptoeconomic incentives, community validation, and algorithmic reputation scoring. The protocol creates a trustless environment where participants establish credible digital identities through economic commitment, peer endorsements, and sustained network participation.

## Overview

This smart contract implements a decentralized identity verification system that combines:
- **Economic Staking**: Participants commit STX tokens to prove their investment in maintaining a good reputation
- **Peer Endorsements**: Community-driven validation through mutual endorsements
- **Reputation Scoring**: Dynamic algorithmic scoring based on stake, endorsements, and time decay
- **Anti-Sybil Protection**: Multiple verification layers to prevent fake identity creation

## Key Features

### **Economic Security**
- Minimum stake requirements (1 STX default)
- Time-locked stake commitments
- Slashing protection through restriction mechanisms

### **Community Validation**
- Peer-to-peer endorsement system
- Minimum endorsement thresholds (3 endorsements default)
- Cooldown periods to prevent spam endorsements

### **Dynamic Reputation**
- Algorithmic reputation scoring (0-1000 scale)
- Time-based reputation decay
- Multi-factor reputation calculation

### **Anti-Sybil Defense**
- Economic barriers to entry
- Community verification requirements
- Administrative restriction capabilities
- Sybil attack reporting system

## Protocol Parameters

| Parameter | Default Value | Description |
|-----------|---------------|-------------|
| **Minimum Stake** | 1,000,000 µSTX (1 STX) | Base economic commitment required |
| **Required Endorsements** | 3 | Minimum peer validations needed |
| **Endorsement Cooldown** | 144 blocks (~24 hours) | Time between endorsements |
| **Reputation Decay** | 10% daily | Daily reputation degradation rate |
| **Identity Validity Window** | 4,320 blocks (~30 days) | Verification period duration |
| **Max Reputation Score** | 1,000 | Maximum achievable reputation |

## Core Functions

### Economic Stake Management

#### `deposit-stake`
```clarity
(deposit-stake (stake-amount uint) (lockup-blocks uint))
```
Commit STX tokens to the protocol with a specified lockup period.

**Parameters:**
- `stake-amount`: Amount of STX to stake (in µSTX)
- `lockup-blocks`: Number of blocks to lock the stake

**Requirements:**
- Stake amount > 0
- Participant not restricted
- Sufficient STX balance

#### `withdraw-stake`
```clarity
(withdraw-stake (withdrawal-amount uint))
```
Withdraw committed stake after lockup period expires.

**Parameters:**
- `withdrawal-amount`: Amount to withdraw (in µSTX)

**Requirements:**
- Lockup period expired
- Sufficient staked balance
- Remaining stake meets minimum requirements

### Peer Validation System

#### `endorse-participant`
```clarity
(endorse-participant (target-participant principal))
```
Endorse another participant's identity to increase their reputation.

**Parameters:**
- `target-participant`: Principal address to endorse

**Requirements:**
- Endorser has minimum stake
- Cannot endorse self
- Cooldown period respected
- Target not restricted

### Identity Verification

#### `verify-participant-identity`
```clarity
(verify-participant-identity (participant principal))
```
Check if a participant meets all identity verification requirements.

**Returns:** `true` if verified, `false` otherwise

**Verification Criteria:**
- Sufficient endorsements (≥3)
- Minimum stake requirement met
- Recent network activity
- Not restricted

### Reputation System

#### `get-reputation-score`
```clarity
(get-reputation-score (participant principal))
```
Calculate current reputation score for a participant.

**Reputation Formula:**
```
base_reputation = (stake_multiplier × 30) + (endorsements × 10 × 20)
time_adjusted = base_reputation × (100 - decay_factor) / 100
final_score = min(1000, time_adjusted)
```

## Query Functions

### Participant Information
- `get-stake-info`: View stake amount and unlock height
- `get-endorsement-info`: View endorsement count and last endorsement
- `get-restriction-status`: Check if participant is restricted

### Protocol Configuration
- `get-endorsement-threshold`: Current endorsement requirements
- Various parameter getters for protocol state

## Administrative Functions

### Protocol Management
- `set-endorsement-threshold`: Update minimum endorsement requirements
- `set-minimum-stake`: Adjust minimum stake amount
- `set-reputation-decay`: Modify daily reputation decay rate
- `transfer-admin-rights`: Transfer administrative control

### Participant Management
- `restrict-participant`: Restrict malicious participants
- `unrestrict-participant`: Remove restrictions
- `report-sybil-attack`: Community reporting mechanism

## Security Features

### Access Control
- Administrative functions protected by admin-only access
- Self-referential operations prevented
- Input validation on all parameters

### Economic Security
- Minimum stake requirements prevent low-cost attacks
- Time-locked stakes increase attack costs
- Reputation decay prevents abandoned account exploitation

### Community Defense
- Peer endorsement requirements
- Sybil attack reporting system
- Administrative restriction capabilities

## Error Codes

| Code | Error | Description |
|------|-------|-------------|
| u1 | `ERR-UNAUTHORIZED-ACCESS` | Admin-only function called by non-admin |
| u2 | `ERR-DUPLICATE-VALIDATION-ATTEMPT` | Attempting duplicate validation |
| u3 | `ERR-INSUFFICIENT-STAKE-FUNDS` | Insufficient stake balance |
| u4 | `ERR-COOLDOWN-PERIOD-ACTIVE` | Action attempted during cooldown |
| u5 | `ERR-SELF-VALIDATION-PROHIBITED` | Cannot validate own identity |
| u6 | `ERR-IDENTITY-RESTRICTED` | Participant is restricted |
| u7 | `ERR-REPUTATION-TOO-LOW` | Insufficient reputation for action |
| u8 | `ERR-VERIFICATION-FAILED` | Identity verification failed |
| u9 | `ERR-INVALID-PARAMETER` | Invalid function parameter |
| u10 | `ERR-ARITHMETIC-OVERFLOW` | Arithmetic operation overflow |
| u11 | `ERR-INVALID-PRINCIPAL` | Invalid principal address |
| u12 | `ERR-INVALID-STRING-INPUT` | Invalid string input |

## Usage Examples

### Basic Identity Setup
```clarity
;; 1. Deposit initial stake
(contract-call? .identity-protocol deposit-stake u1000000 u144)

;; 2. Get endorsements from 3+ verified participants
;; (Other participants call endorse-participant with your address)

;; 3. Verify your identity
(contract-call? .identity-protocol verify-participant-identity tx-sender)
```

### Checking Reputation
```clarity
;; Get your current reputation score
(contract-call? .identity-protocol get-reputation-score tx-sender)

;; Check stake information
(contract-call? .identity-protocol get-stake-info tx-sender)
```

### Administrative Operations
```clarity
;; Update minimum stake (admin only)
(contract-call? .identity-protocol set-minimum-stake u2000000)

;; Restrict malicious participant (admin only)
(contract-call? .identity-protocol restrict-participant 'SP1ABC... "Sybil attack detected")
```

## Reputation Scoring Algorithm

The reputation system uses a multi-factor algorithm:

1. **Stake Component**: `(staked_amount / minimum_stake) × 30`
2. **Endorsement Component**: `endorsement_count × 10 × 20`
3. **Time Decay**: Applied daily based on inactivity
4. **Maximum Cap**: Score capped at 1,000 points

### Reputation Decay
- **Rate**: 10% daily (configurable)
- **Trigger**: Blocks since last reputation update
- **Calculation**: `decay_factor = min(100, daily_decay × days_elapsed)`

## Gas Optimization

The contract includes several gas optimization features:
- Efficient data structures using maps
- Arithmetic overflow protection
- Minimal storage operations
- Read-only functions for queries

## Security Considerations

### Potential Attack Vectors
1. **Economic Attacks**: Mitigated by minimum stake requirements
2. **Sybil Attacks**: Prevented by endorsement requirements
3. **Collusion**: Reduced by reputation decay and time locks
4. **Administrative Abuse**: Mitigated by community oversight

### Best Practices
- Regular reputation updates to maintain accurate scores
- Community participation in endorsement process
- Monitoring for suspicious patterns
- Appropriate stake amounts for security level needed