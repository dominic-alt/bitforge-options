# BitForge Options Protocol

[![Clarity Version](https://img.shields.io/badge/Clarity-3.0-blue.svg)](https://docs.stacks.co/clarity)
[![Stacks Network](https://img.shields.io/badge/Stacks-Mainnet-orange.svg)](https://www.stacks.co/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/Tests-Passing-brightgreen.svg)](#testing)

> **A next-generation Bitcoin options trading protocol built on Stacks**

BitForge revolutionizes Bitcoin derivatives trading by bringing institutional-grade options contracts to the Stacks ecosystem. This protocol enables sophisticated financial instruments with full Bitcoin backing through sBTC, delivering unprecedented capital efficiency and risk management capabilities.

## 🚀 Key Features

### Core Functionality

- **Native sBTC-backed Options**: Full support for CALL and PUT options with 100% Bitcoin collateralization
- **Zero-Counterparty Risk**: Automated settlement mechanisms eliminate default risk
- **Dynamic Collateralization**: Intelligent risk controls with real-time market pricing
- **Gas-Optimized Execution**: High-frequency trading capabilities with minimal transaction costs
- **Institutional-Grade Security**: Time-locked smart contract execution with multi-signature governance

### Protocol Capabilities

- **Automated Premium Calculations**: Market-driven pricing with oracle integration
- **Flexible Expiry Management**: Customizable expiration periods from 24 hours to 1 year
- **Real-time Position Tracking**: Comprehensive user portfolio management
- **Intrinsic Value Calculations**: Dynamic valuation based on current market conditions

## 🏗️ Architecture

### Smart Contract Structure

```
BitForge Options Protocol
├── Core Functions
│   ├── forge-option          # Create new option contracts
│   ├── acquire-option        # Purchase existing options
│   ├── execute-option        # Exercise profitable options
│   └── claim-expired-collateral # Reclaim collateral after expiry
├── Read-Only Functions
│   ├── get-option-details    # Retrieve contract information
│   ├── get-user-stats        # User position analytics
│   ├── get-protocol-metrics  # Global protocol statistics
│   └── calculate-intrinsic-value # Real-time option valuation
└── Security Features
    ├── Input validation      # Comprehensive parameter checking
    ├── Access controls       # Permission-based function execution
    └── State management      # Atomic transaction processing
```

### Data Structures

#### Option Contract

```clarity
{
  writer: principal,          // Option creator
  holder: principal,          // Current option owner
  option-type: string-ascii,  // "CALL" or "PUT"
  strike-price: uint,         // Exercise price
  premium: uint,              // Option cost
  collateral: uint,           // Locked sBTC amount
  expiry-block: uint,         // Expiration block height
  is-settled: bool,           // Settlement status
  created-block: uint         // Creation timestamp
}
```

## 🛠️ Installation & Setup

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) >= 2.0
- [Node.js](https://nodejs.org/) >= 18.0
- [Git](https://git-scm.com/)

### Quick Start

```bash
# Clone the repository
git clone https://github.com/dominic-alt/bitforge-options.git
cd bitforge-options

# Install dependencies
npm install

# Check contract syntax
clarinet check

# Run tests
npm test

# Deploy to devnet
clarinet deploy --devnet
```

### Development Environment

```bash
# Start Clarinet console
clarinet console

# Format code
clarinet fmt --in-place

# Generate documentation
clarinet docs

# Watch mode for testing
npm run test:watch
```

## 📖 Usage Guide

### Creating Options (Option Writers)

```clarity
;; Create a CALL option
(contract-call? .bitforge-options forge-option
  .sbtc-token          ;; sBTC token contract
  "CALL"               ;; Option type
  u5500000000000       ;; Strike price ($55,000)
  u50000000000         ;; Premium ($500)
  u100000000000        ;; Collateral ($1,000)
  u1152)               ;; Expiry (8 days from now)
```

### Acquiring Options (Option Buyers)

```clarity
;; Purchase an existing option
(contract-call? .bitforge-options acquire-option
  .sbtc-token          ;; sBTC token contract
  u1)                  ;; Option ID
```

### Exercising Options

```clarity
;; Exercise a profitable option
(contract-call? .bitforge-options execute-option
  .sbtc-token          ;; sBTC token contract
  u1)                  ;; Option ID
```

### Reclaiming Collateral

```clarity
;; Claim expired collateral (writers only)
(contract-call? .bitforge-options claim-expired-collateral
  .sbtc-token          ;; sBTC token contract
  u1)                  ;; Option ID
```

## 📊 Protocol Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `BTC-PRECISION` | 100,000,000 | 8 decimal places for Bitcoin precision |
| `MIN-EXPIRY-BLOCKS` | 144 | 24-hour minimum expiration |
| `MAX-EXPIRY-BLOCKS` | 52,560 | 1-year maximum expiration |
| `PROTOCOL-ADMIN` | tx-sender | Initial governance authority |

## 🔒 Security Model

### Risk Mitigation

- **100% Collateralization**: All options are fully backed by sBTC
- **Time-locked Execution**: Prevents premature settlement
- **Input Validation**: Comprehensive parameter checking
- **Access Controls**: Role-based function permissions

### Error Handling

- `ERR-UNAUTHORIZED (u100)`: Insufficient permissions
- `ERR-OPTION-NOT-FOUND (u102)`: Invalid option ID
- `ERR-EXPIRED (u103)`: Option past expiration
- `ERR-ALREADY-SETTLED (u107)`: Duplicate settlement attempt

## 🧪 Testing

### Running Tests

```bash
# Run all tests
npm test

# Run with coverage report
npm run test:report

# Watch mode for development
npm run test:watch
```

### Test Structure

```typescript
describe("BitForge Options Protocol", () => {
  it("should create options correctly", () => {
    // Test option creation
  });
  
  it("should handle option acquisition", () => {
    // Test option purchasing
  });
  
  it("should execute profitable options", () => {
    // Test option exercise
  });
});
```

## 📈 Protocol Metrics

### Read-Only Functions

```clarity
;; Get comprehensive protocol statistics
(contract-call? .bitforge-options get-protocol-metrics)

;; Retrieve specific option details
(contract-call? .bitforge-options get-option-details u1)

;; Check user position summary
(contract-call? .bitforge-options get-user-stats 'SP1ABC...)

;; Calculate current intrinsic value
(contract-call? .bitforge-options calculate-intrinsic-value u1)
```

## 🤝 Contributing

We welcome contributions to the BitForge Options Protocol! Please follow these guidelines:

### Development Workflow

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feat/new-feature`
3. **Write tests** for your changes
4. **Ensure all tests pass**: `npm test`
5. **Format code**: `clarinet fmt --in-place`
6. **Submit a pull request**

### Code Standards

- Follow Clarity best practices
- Include comprehensive comments
- Maintain gas efficiency
- Write thorough test coverage
- Update documentation as needed

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Resources

- [Stacks Documentation](https://docs.stacks.co/)
- [Clarity Language Reference](https://docs.stacks.co/clarity)
- [sBTC Documentation](https://docs.stacks.co/stacks-101/sbtc)
- [Clarinet Documentation](https://docs.hiro.so/clarinet)
