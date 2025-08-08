# YieldFortress Protocol

![YieldFortress](https://img.shields.io/badge/Protocol-YieldFortress-orange)
![Stacks](https://img.shields.io/badge/Built%20on-Stacks-purple)
![Clarity](https://img.shields.io/badge/Language-Clarity-blue)
![License](https://img.shields.io/badge/License-MIT-green)

*Revolutionary liquid staking infrastructure with algorithmic yield optimization and community-driven governance mechanisms built on Bitcoin's secure foundation.*

## 🚀 Overview

YieldFortress represents the next evolution in decentralized finance, engineered specifically for the Bitcoin ecosystem through Stacks L2. This protocol introduces sophisticated capital efficiency mechanisms that allow participants to maximize their STX holdings while maintaining liquidity and participating in protocol governance decisions.

Built for the future of Bitcoin DeFi, YieldFortress combines cutting-edge financial engineering with battle-tested security practices to deliver unparalleled value to the decentralized finance ecosystem.

## ✨ Key Features

### 🏛️ **Liquid Staking Infrastructure**

- **Flexible Staking**: Stake STX tokens with optional time-lock periods for enhanced rewards
- **Instant Liquidity**: Maintain liquidity while earning staking rewards
- **Tier-Based Rewards**: Progressive reward multipliers based on stake amount
- **Cooldown Protection**: Mandatory cooling period for secure withdrawals

### 📊 **Multi-Tier System**

| Tier | Minimum Stake | Reward Multiplier | Features |
|------|---------------|-------------------|----------|
| 🥉 **Copper** | 1M STX | 1.0x | Basic staking |
| 🥈 **Silver** | 5M STX | 1.5x | Enhanced rewards + governance |
| 💎 **Platinum** | 10M STX | 2.0x | Premium features + priority governance |

### 🗳️ **Decentralized Governance**

- **Community Proposals**: Submit and vote on protocol improvements
- **Weighted Voting**: Voting power proportional to stake amount
- **Transparent Process**: On-chain governance with verifiable results
- **Minimum Thresholds**: Ensures meaningful participation

### 🔒 **Security Features**

- **Emergency Pause**: Circuit breaker for security incidents
- **Time-Lock Mechanisms**: Enhanced security for withdrawals
- **Owner Controls**: Administrative functions for protocol safety
- **Input Validation**: Comprehensive parameter validation

## 🏗️ Architecture

### Core Components

#### **Smart Contract Structure**

```clarity
contracts/
└── yield-fortress.clar    # Main protocol contract
```

#### **Data Structures**

- `UserPositions`: User portfolio management and tier tracking
- `StakingPositions`: Individual staking records with rewards
- `Proposals`: Governance proposal management
- `TierLevels`: Configuration for reward tiers

#### **Token Economics**

- **Base Reward Rate**: 5% APY baseline
- **Tier Multipliers**: 1.0x - 2.0x based on stake amount
- **Time-Lock Bonuses**: Up to 1.5x for longer commitments
- **Governance Tokens**: Analytics tokens for protocol participation

## 🛠️ Installation & Setup

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) >= 1.0.0
- [Node.js](https://nodejs.org/) >= 16.0.0
- [Stacks Wallet](https://www.hiro.so/wallet) for testnet/mainnet interaction

### Quick Start

1. **Clone the repository**

   ```bash
   git clone https://github.com/harriswilson-1/yield-fortress.git
   cd yield-fortress
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Check contract syntax**

   ```bash
   clarinet check
   ```

4. **Run tests**

   ```bash
   npm test
   ```

5. **Deploy to testnet**

   ```bash
   clarinet integrate
   ```

## 📋 Usage Guide

### For Stakers

#### **Stake STX Tokens**

```clarity
;; Stake 5M STX with 30-day lock period
(contract-call? .yield-fortress stake-stx u5000000 u4320)
```

#### **Initiate Withdrawal**

```clarity
;; Start unstaking process
(contract-call? .yield-fortress initiate-unstake u1000000)
```

#### **Complete Withdrawal**

```clarity
;; Complete withdrawal after cooldown
(contract-call? .yield-fortress complete-unstake)
```

### For Governance Participants

#### **Create Proposal**

```clarity
;; Submit governance proposal
(contract-call? .yield-fortress create-proposal 
  u"Increase base reward rate to 6%" 
  u1440)
```

#### **Vote on Proposal**

```clarity
;; Vote on proposal ID 1
(contract-call? .yield-fortress vote-on-proposal u1 true)
```

### Query Functions

#### **Check STX Pool**

```clarity
(contract-call? .yield-fortress get-stx-pool)
```

#### **Get Proposal Count**

```clarity
(contract-call? .yield-fortress get-proposal-count)
```

## 🔧 Configuration

### Environment Variables

```toml
# Devnet Configuration
[devnet]
enable_subnet_node = true
subnet_node_rpc_port = 30443
subnet_node_p2p_port = 30444

# Contract Settings
minimum_stake = 1000000  # 1M uSTX
cooldown_period = 1440   # 24 hours in blocks
base_reward_rate = 500   # 5% APY
```

### Tier Configuration

The protocol supports three tiers with different minimum stakes and reward multipliers:

- **Copper Tier**: Entry-level (1M STX minimum)
- **Silver Tier**: Intermediate (5M STX minimum)  
- **Platinum Tier**: Premium (10M STX minimum)

## 🧪 Testing

### Test Suite

```bash
# Run all tests
npm test

# Run specific test file
npm test -- tests/yield-fortress.test.ts

# Run with coverage
npm run test:coverage
```

### Test Coverage

- ✅ Staking functionality
- ✅ Unstaking with cooldown
- ✅ Tier calculation logic
- ✅ Governance proposal system
- ✅ Voting mechanisms
- ✅ Administrative controls
- ✅ Error handling

## 🔍 Error Codes

| Code | Error | Description |
|------|-------|-------------|
| `1000` | `ERR-NOT-AUTHORIZED` | Insufficient permissions |
| `1001` | `ERR-INVALID-PROTOCOL` | Invalid protocol parameters |
| `1002` | `ERR-INVALID-AMOUNT` | Invalid token amount |
| `1003` | `ERR-INSUFFICIENT-STX` | Insufficient STX balance |
| `1004` | `ERR-COOLDOWN-ACTIVE` | Withdrawal cooldown in progress |
| `1005` | `ERR-NO-STAKE` | No staking position found |
| `1006` | `ERR-BELOW-MINIMUM` | Below minimum stake requirement |
| `1007` | `ERR-PAUSED` | Contract is paused |

## 🚦 Deployment

### Testnet Deployment

```bash
# Deploy to testnet
clarinet integrate --network testnet

# Verify deployment
clarinet console --network testnet
```

### Mainnet Deployment

```bash
# Deploy to mainnet
clarinet integrate --network mainnet

# Initialize contract
(contract-call? .yield-fortress initialize-contract)
```

## 🤝 Contributing

We welcome contributions from the community! Please read our [Contributing Guide](CONTRIBUTING.md) before submitting pull requests.

### Development Workflow

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Add tests for new functionality
5. Ensure all tests pass (`npm test`)
6. Commit your changes (`git commit -m 'Add amazing feature'`)
7. Push to the branch (`git push origin feature/amazing-feature`)
8. Open a Pull Request

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Links

- **Documentation**: [docs.yieldfortress.io](https://docs.yieldfortress.io)
- **Discord**: [discord.gg/yieldfortress](https://discord.gg/yieldfortress)
- **Twitter**: [@YieldFortress](https://twitter.com/YieldFortress)
- **Medium**: [medium.com/@yieldfortress](https://medium.com/@yieldfortress)

## ⚠️ Disclaimers

- This protocol is experimental and under active development
- Smart contracts have been audited but use at your own risk
- Always test on testnet before mainnet deployment
- DeFi protocols carry inherent financial risks

## 🙏 Acknowledgments

- [Stacks Foundation](https://stacks.org/) for the robust blockchain infrastructure
- [Hiro Systems](https://hiro.so/) for development tools and support
- The Bitcoin and Stacks communities for continuous feedback and contributions

---

Built with ❤️ for the Bitcoin ecosystem

Made possible by [Stacks](https://stacks.org) | Powered by [Clarity](https://clarity-lang.org)
