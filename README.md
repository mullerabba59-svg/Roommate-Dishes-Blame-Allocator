# Roommate-Dishes-Blame-Allocator

Scientifically proves it's definitely their turn, not yours.

## Overview

The Roommate-Dishes-Blame-Allocator is a blockchain-based accountability system designed to resolve the age-old roommate dispute: whose turn is it to do the dishes? This smart contract system leverages the immutable nature of blockchain technology to create an indisputable record of kitchen responsibilities and negligence.

## Problem Statement

Shared living spaces often suffer from:
- Disputes over whose turn it is to clean dishes
- Lack of accountability for kitchen cleanliness
- Passive-aggressive note wars
- Ambiguous responsibility tracking
- Difficulty in proving negligence patterns

## Solution

Our system provides two core smart contracts that work together to:
1. **Track kitchen abandonment incidents** with timestamped photographic evidence
2. **Generate passive-aggressive communications** with perfect diplomatic precision

## Smart Contracts

### 1. strategic-kitchen-abandonment-tracker

Documents evidence of negligence via timestamped sink photos.

**Key Features:**
- Records incidents with timestamps
- Links evidence (photo hashes) to specific roommates
- Maintains a permanent, tamper-proof history
- Calculates abandonment scores per roommate
- Provides statistical proof of negligence patterns

**Use Cases:**
- Submit photo evidence of unwashed dishes
- Query historical abandonment records
- Calculate who has the most violations
- Generate reports for landlord disputes

### 2. passive-aggressive-note-generator

Creates perfectly measured disappointed communication.

**Key Features:**
- Generates contextually appropriate messages
- Calibrates tone based on violation severity
- Maintains diplomatic phrasing standards
- Records note issuance history
- Prevents message escalation beyond reasonable bounds

**Use Cases:**
- Generate notes for first-time offenders
- Escalate messaging for repeat violations
- Archive all communications on-chain
- Prove attempted diplomatic resolution

## Technical Architecture

### Technology Stack
- **Language:** Clarity (Stacks Blockchain)
- **Framework:** Clarinet
- **Testing:** Vitest
- **Deployment:** Stacks Testnet/Mainnet

### Data Structures
- Incident records with metadata
- Roommate profiles and scores
- Evidence hashes (IPFS/permanent storage)
- Note generation history
- Violation severity levels

## Getting Started

### Prerequisites
```bash
# Install Clarinet
curl -L https://www.hiro.so/clarinet/install.sh | bash

# Verify installation
clarinet --version
```

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/Roommate-Dishes-Blame-Allocator.git

# Navigate to project directory
cd Roommate-Dishes-Blame-Allocator

# Check contract syntax
clarinet check

# Run tests
npm test
```

### Development Workflow

```bash
# Create new contract
clarinet contract new <contract-name>

# Check contract syntax
clarinet check

# Run tests
clarinet test

# Deploy to devnet
clarinet deploy --devnet
```

## Usage Examples

### Recording an Incident
```clarity
(contract-call? .strategic-kitchen-abandonment-tracker 
    record-incident 
    tx-sender 
    "photo-hash-xyz123" 
    u1234567890)
```

### Generating a Note
```clarity
(contract-call? .passive-aggressive-note-generator 
    generate-note 
    'SP123...ABC 
    u3)
```

### Querying Violations
```clarity
(contract-call? .strategic-kitchen-abandonment-tracker 
    get-roommate-score 
    'SP123...ABC)
```

## Security Considerations

- All data is stored on-chain and immutable
- Evidence should be stored off-chain (IPFS) with hashes on-chain
- Access controls prevent unauthorized evidence tampering
- Privacy considerations for roommate data

## Future Enhancements

- [ ] Integration with smart home IoT sensors
- [ ] Automatic penalty systems (restricted kitchen access)
- [ ] Gamification and reward mechanisms
- [ ] Mobile app for incident reporting
- [ ] AI-powered fairness algorithms
- [ ] Integration with shared expense tracking
- [ ] Landlord arbitration modules

## Contributing

Contributions are welcome! Please follow these guidelines:
1. Fork the repository
2. Create a feature branch
3. Write tests for new functionality
4. Ensure all tests pass (`clarinet test`)
5. Submit a pull request

## Testing

```bash
# Run all tests
npm test

# Run specific test file
npm test -- strategic-kitchen-abandonment-tracker.test.ts

# Run with coverage
npm test -- --coverage
```

## License

MIT License - Feel free to use this system to resolve your own roommate disputes.

## Disclaimer

This project is intended as a humorous yet functional solution to real roommate conflicts. While the blockchain provides immutable records, always prioritize respectful communication with your roommates. No smart contract can replace basic human decency and cleaning up after yourself.

## Support

For issues, questions, or feature requests, please open an issue on GitHub.

## Acknowledgments

Built with ❤️ and frustration by developers who have experienced one too many passive-aggressive kitchen notes.

---

**Remember:** The best way to avoid blame allocation is to do your dishes. But if your roommate won't, at least you'll have blockchain proof.
