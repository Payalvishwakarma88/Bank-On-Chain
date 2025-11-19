# Bank On Chain

## Project Description
The Bank On Chain contract provides a simple banking system on the Stellar blockchain. It allows addresses to deposit funds and check their balance, creating a decentralized banking solution. This contract demonstrates basic financial operations on-chain, enabling transparent and immutable record-keeping of deposits. The blockchain-based approach ensures that all transactions are verifiable and cannot be altered, providing trust and security for users.

This contract serves as a foundational example of how traditional banking operations can be implemented on a blockchain. It showcases the power of decentralized finance (DeFi) by removing the need for intermediaries while maintaining security and transparency. The contract is designed to be simple yet robust, making it an excellent starting point for more complex financial applications.

**Key Benefits:**
- **Decentralized Banking**: No central authority controls the funds or records
- **Transparent Transactions**: All deposits and balances are publicly verifiable
- **Immutable Records**: Financial transactions cannot be altered once recorded
- **Trustless System**: Users don't need to trust a third party
- **Low Fees**: Minimal transaction costs compared to traditional banking
- **Global Access**: Available to anyone with internet access, 24/7

![Contract Explorer](img/contract-explorer.png)

**Contract Address:** `CCHUWZ2F6OOBJJBGDKCSF5UPOZS4QPOSDPVOAXJZHDTQZ2SVDXYTFZL6`

**View on Stellar Expert:** [https://stellar.expert/explorer/testnet/contract/CCHUWZ2F6OOBJJBGDKCSF5UPOZS4QPOSDPVOAXJZHDTQZ2SVDXYTFZL6](https://stellar.expert/explorer/testnet/contract/CCHUWZ2F6OOBJJBGDKCSF5UPOZS4QPOSDPVOAXJZHDTQZ2SVDXYTFZL6)

## Features
- Simple getter function to retrieve account balance
- Simple setter function to deposit funds
- Basic storage model using address-to-balance mapping
- Minimal, gas-efficient logic

## Functions
- `deposit(address, amount)` - Deposits the specified amount for an address
- `get_balance(address)` - Returns the current balance for an address

## Building the Contract

To build use:
```bash
stellar contract build
```

## Deploy to Testnet
Run:

```bash
stellar contract deploy \
  --wasm target/wasm32v1-none/release/project-2.wasm \
  --source-account alice \
  --network testnet \
  --alias project-2
```


