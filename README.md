# VoteGrade

Assigns an on-chain quality grade to governance proposals, reflecting success rate and community adoption on the Stacks blockchain.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technical Specifications](#technical-specifications)
- [Installation](#installation)
- [Usage](#usage)
- [Contract Functions](#contract-functions)
- [Deployment](#deployment)
- [Security Considerations](#security-considerations)
- [Testing](#testing)
- [Contributing](#contributing)
- [License](#license)

## Overview

VoteGrade is a Clarity smart contract designed to provide transparent, on-chain quality assessments for governance proposals. By tracking voting outcomes, participation rates, and community engagement metrics, VoteGrade calculates and stores quality grades that help stakeholders evaluate proposal effectiveness and governance health.

### Problem Statement

Governance systems often lack transparency in evaluating the quality and effectiveness of proposals. Community members need objective metrics to:
- Assess proposal success rates
- Measure community adoption and participation
- Track governance health over time
- Make informed decisions about future proposals

### Solution

VoteGrade provides an immutable, transparent grading system that:
- Records proposal outcomes on-chain
- Calculates quality scores based on configurable metrics
- Enables historical analysis of governance effectiveness
- Supports data-driven governance improvements

## Features

- **On-Chain Grade Storage**: All proposal grades are permanently stored on the Stacks blockchain
- **Configurable Grading Criteria**: Flexible parameters for calculating quality scores
- **Success Rate Tracking**: Monitor pass/fail rates across proposals
- **Community Adoption Metrics**: Track voter participation and engagement levels
- **Historical Analysis**: Query historical grades for trend analysis
- **Transparent Methodology**: Open-source grading algorithms visible to all participants
- **Permissioned Grade Assignment**: Controlled access for grade updates to ensure data integrity
- **Read-Only Public Access**: Anyone can query grades and metrics

## Technical Specifications

| Specification | Details |
|--------------|---------|
| Blockchain | Stacks |
| Language | Clarity |
| Clarity Version | 3 |
| Epoch | Latest |
| Framework | Clarinet |

### Architecture

```
VoteGrade_contract/
├── contracts/
│   └── VoteGrade.clar       # Main contract
├── tests/
│   └── VoteGrade.test.ts    # Unit tests
├── settings/                 # Deployment configurations
├── Clarinet.toml            # Project configuration
├── package.json             # Node.js dependencies
└── vitest.config.js         # Test configuration
```

## Installation

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) (v2.0.0 or later)
- [Node.js](https://nodejs.org/) (v18.0.0 or later)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)

### Setup

1. Clone the repository:

```bash
git clone https://github.com/your-org/VoteGrade.git
cd VoteGrade
```

2. Install dependencies:

```bash
cd VoteGrade_contract
npm install
```

3. Verify the installation:

```bash
clarinet check
```

## Usage

### Local Development Console

Start the Clarinet console for interactive development:

```bash
cd VoteGrade_contract
clarinet console
```

### Example Interactions

#### Registering a Proposal

```clarity
(contract-call? .VoteGrade register-proposal u1 "Proposal Title")
```

#### Recording Voting Results

```clarity
(contract-call? .VoteGrade record-vote-result
    u1          ;; proposal-id
    u750        ;; votes-for
    u250        ;; votes-against
    u1000       ;; total-eligible-voters
)
```

#### Calculating and Assigning Grade

```clarity
(contract-call? .VoteGrade calculate-grade u1)
```

#### Querying a Proposal Grade

```clarity
(contract-call? .VoteGrade get-proposal-grade u1)
```

## Contract Functions

### Public Functions

#### `register-proposal`
Registers a new proposal for grading.

```clarity
(define-public (register-proposal (proposal-id uint) (title (string-ascii 256)))
    ...
)
```

**Parameters:**
- `proposal-id`: Unique identifier for the proposal
- `title`: Human-readable proposal title

**Returns:** `(response bool uint)` - Success or error code

---

#### `record-vote-result`
Records the voting outcome for a registered proposal.

```clarity
(define-public (record-vote-result
    (proposal-id uint)
    (votes-for uint)
    (votes-against uint)
    (total-eligible uint))
    ...
)
```

**Parameters:**
- `proposal-id`: Identifier of the registered proposal
- `votes-for`: Number of votes in favor
- `votes-against`: Number of votes against
- `total-eligible`: Total number of eligible voters

**Returns:** `(response bool uint)` - Success or error code

---

#### `calculate-grade`
Calculates and stores the quality grade for a proposal.

```clarity
(define-public (calculate-grade (proposal-id uint))
    ...
)
```

**Parameters:**
- `proposal-id`: Identifier of the proposal to grade

**Returns:** `(response uint uint)` - The calculated grade or error code

---

#### `update-grading-parameters`
Updates the grading algorithm parameters (admin only).

```clarity
(define-public (update-grading-parameters
    (success-weight uint)
    (participation-weight uint))
    ...
)
```

**Parameters:**
- `success-weight`: Weight given to pass/fail outcome (0-100)
- `participation-weight`: Weight given to voter turnout (0-100)

**Returns:** `(response bool uint)` - Success or error code

### Read-Only Functions

#### `get-proposal-grade`
Retrieves the grade for a specific proposal.

```clarity
(define-read-only (get-proposal-grade (proposal-id uint))
    ...
)
```

**Returns:** `(optional { grade: uint, success-rate: uint, participation-rate: uint })`

---

#### `get-proposal-info`
Retrieves full proposal information including voting data.

```clarity
(define-read-only (get-proposal-info (proposal-id uint))
    ...
)
```

**Returns:** `(optional { title: (string-ascii 256), votes-for: uint, votes-against: uint, grade: uint })`

---

#### `get-average-grade`
Calculates the average grade across all proposals.

```clarity
(define-read-only (get-average-grade)
    ...
)
```

**Returns:** `uint` - Average grade value

---

#### `get-grading-parameters`
Returns current grading algorithm parameters.

```clarity
(define-read-only (get-grading-parameters)
    ...
)
```

**Returns:** `{ success-weight: uint, participation-weight: uint }`

### Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| u100 | `err-not-authorized` | Caller lacks required permissions |
| u101 | `err-proposal-exists` | Proposal ID already registered |
| u102 | `err-proposal-not-found` | Proposal ID does not exist |
| u103 | `err-already-graded` | Proposal has already been graded |
| u104 | `err-invalid-parameters` | Invalid function parameters |
| u105 | `err-no-votes-recorded` | No voting data available |

## Deployment

### Testnet Deployment

1. Configure your testnet settings in `settings/Testnet.toml`

2. Deploy using Clarinet:

```bash
clarinet deployments generate --testnet
clarinet deployments apply -p deployments/default.testnet-plan.yaml
```

### Mainnet Deployment

1. Configure mainnet settings in `settings/Mainnet.toml`

2. Ensure your wallet has sufficient STX for deployment fees

3. Deploy to mainnet:

```bash
clarinet deployments generate --mainnet
clarinet deployments apply -p deployments/default.mainnet-plan.yaml
```

### Post-Deployment Verification

After deployment, verify the contract:

```bash
# Check contract on explorer
# Testnet: https://explorer.stacks.co/txid/<tx-id>?chain=testnet
# Mainnet: https://explorer.stacks.co/txid/<tx-id>?chain=mainnet
```

## Security Considerations

### Access Control

- **Admin Functions**: Functions that modify grading parameters are restricted to authorized principals
- **Proposal Registration**: Consider implementing allowlists for proposal registration
- **Grade Finality**: Once calculated, grades should be immutable to maintain integrity

### Input Validation

- All numeric inputs are validated against expected ranges
- Proposal IDs are checked for existence before operations
- Weights must sum to 100 to ensure proper grade calculation

### Best Practices

1. **Audit Before Mainnet**: Have the contract audited by a reputable security firm before mainnet deployment
2. **Multi-sig Admin**: Use a multi-signature wallet for admin functions
3. **Gradual Rollout**: Test extensively on testnet before mainnet deployment
4. **Monitor Events**: Implement off-chain monitoring for contract events
5. **Upgrade Path**: Consider implementing a proxy pattern for future upgrades

### Known Limitations

- Grades are based solely on on-chain voting data
- Historical grades cannot be modified once calculated
- Gas costs scale with the number of registered proposals

## Testing

### Running Tests

Execute the test suite:

```bash
cd VoteGrade_contract
npm test
```

Or using Clarinet directly:

```bash
clarinet test
```

### Test Coverage

```bash
npm run test:coverage
```

### Writing Tests

Tests are located in `VoteGrade_contract/tests/` and use the Vitest framework with Clarinet's testing SDK.

Example test structure:

```typescript
import { describe, it, expect } from 'vitest';
import { Cl } from '@stacks/transactions';

describe('VoteGrade', () => {
    it('should register a new proposal', () => {
        // Test implementation
    });

    it('should calculate grade correctly', () => {
        // Test implementation
    });
});
```

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Make your changes
4. Run tests (`npm test`)
5. Commit your changes (`git commit -m 'Add new feature'`)
6. Push to the branch (`git push origin feature/new-feature`)
7. Open a Pull Request

### Code Style

- Follow Clarity best practices
- Document all public functions
- Include unit tests for new functionality
- Update README for API changes

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Resources

- [Clarity Language Documentation](https://docs.stacks.co/clarity)
- [Clarinet Documentation](https://docs.hiro.so/clarinet)
- [Stacks Blockchain](https://www.stacks.co/)
- [Hiro Developer Tools](https://www.hiro.so/)

## Support

For questions and support:
- Open an issue on GitHub
- Join the Stacks Discord community
- Review the Clarity documentation
