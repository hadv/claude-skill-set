# WalletConnect Claude Skill

A comprehensive Claude skill for implementing WalletConnect v2 integration in web applications, based on real-world production experience from the ΞTHΛURΛ wallet project.

## What This Skill Covers

This skill provides expert knowledge on:

- **WalletConnect v2 Architecture**: Understanding Web3Wallet, Core, and Sign Protocol
- **Complete Implementation**: From initialization to session management
- **React Integration**: Context pattern with proper state management
- **Event Handling**: Session proposals, requests, and disconnections
- **Method Support**: Transaction sending, message signing, typed data signing
- **Smart Contract Wallets**: ERC-4337 Account Abstraction integration
- **Security Best Practices**: User confirmation, validation, error handling
- **UI/UX Patterns**: Modal designs, session management interfaces
- **Common Issues**: Solutions to typical problems and edge cases
- **Testing**: Comprehensive testing checklist and test dApps

## Key Features

### Production-Ready Patterns
- ✅ Prevent multiple initializations in React StrictMode
- ✅ Proper event listener setup and cleanup
- ✅ Session persistence across page reloads
- ✅ Error handling and user feedback
- ✅ Support for multiple concurrent sessions

### Smart Contract Wallet Support
- ✅ ERC-4337 UserOperation integration
- ✅ Passkey and 2FA signing flows
- ✅ EIP-1271 signature validation
- ✅ Transaction decoding and display

### Comprehensive Method Coverage
- ✅ `eth_sendTransaction` - Send transactions
- ✅ `personal_sign` - Sign messages
- ✅ `eth_signTypedData_v4` - Sign typed data (EIP-712)
- ✅ `eth_sign` - Legacy message signing
- ⚠️ `eth_signTransaction` - Not supported for smart wallets

## How to Use This Skill

### For Claude AI Assistant

When you need to implement WalletConnect in a project, reference this skill to:

1. **Get Started Quickly**: Use the installation and initialization patterns
2. **Implement Features**: Copy proven patterns for session management
3. **Solve Problems**: Reference the "Common Issues & Solutions" section
4. **Follow Best Practices**: Use the security and UI/UX guidelines
5. **Test Thoroughly**: Use the testing checklist

### Example Prompts

**Basic Implementation:**
> "Using the WalletConnect skill, help me set up WalletConnect v2 in my React wallet application"

**Specific Features:**
> "Based on the WalletConnect skill, show me how to handle eth_sendTransaction requests for an ERC-4337 smart wallet"

**Troubleshooting:**
> "I'm getting multiple initializations in React. Check the WalletConnect skill for the solution"

**UI Components:**
> "Using the WalletConnect skill patterns, help me create a session proposal modal"

## Real-World Example

This skill is based on the production implementation in the ΞTHΛURΛ wallet, which includes:

- **P256Account Integration**: Passkey-based smart contract wallets
- **Account Abstraction**: ERC-4337 UserOperation handling
- **2FA Support**: Dual signature requirements
- **Multi-Network**: Support for multiple EVM chains
- **Session Management**: Full lifecycle handling

## Package Versions

Tested and verified with:
- `@walletconnect/web3wallet`: `1.16.1`
- `@walletconnect/core`: `2.21.0`
- `@walletconnect/utils`: `2.21.0`

## What Makes This Skill Unique

1. **Production-Tested**: Based on real implementation, not just documentation
2. **Smart Wallet Focus**: Specific guidance for ERC-4337 integration
3. **Complete Examples**: Full working code, not just snippets
4. **Problem Solutions**: Actual issues encountered and solved
5. **React Best Practices**: Proper hooks, context, and state management

## Structure

The skill is organized into:

1. **Core Concepts**: Understanding WalletConnect architecture
2. **Implementation Pattern**: Step-by-step setup guide
3. **Common Patterns**: Reusable code patterns
4. **Issues & Solutions**: Troubleshooting guide
5. **Security**: Best practices for safe implementation
6. **Smart Wallet Integration**: ERC-4337 specific guidance
7. **UI/UX**: User interface patterns
8. **Testing**: Comprehensive testing approach
9. **Real-World Example**: Complete working implementation

## Contributing

This skill is based on the ethaura project. To improve it:

1. Test the patterns in your own projects
2. Document any new issues and solutions
3. Add support for additional methods or features
4. Update package versions as they evolve

## References

- [WalletConnect Official Docs](https://docs.walletconnect.com/)
- [ΞTHΛURΛ Wallet](https://github.com/hadv/ethaura)
- [ERC-4337 Specification](https://eips.ethereum.org/EIPS/eip-4337)
- [EIP-1271 Signature Validation](https://eips.ethereum.org/EIPS/eip-1271)

## License

This skill documentation is provided as-is for use with Claude AI assistants.

---

**Created by**: Ha DANG (hadv)  
**Based on**: ΞTHΛURΛ Wallet WalletConnect Implementation  
**Last Updated**: 2025-11-11

