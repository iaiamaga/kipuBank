# KipuBank

A simple smart contract banking system built with Solidity for learning and educational purposes.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Solidity](https://img.shields.io/badge/Solidity-0.8.26-blue.svg)](https://soliditylang.org/)

> ⚠️ **WARNING**: This contract is for educational purposes only. Do not use in production environments.

## Overview

KipuBank is a basic smart contract that implements core banking functionalities on the Ethereum blockchain. It allows users to deposit and withdraw ETH while enforcing deposit caps and withdrawal limits. This project was developed as part of the Ethereum Developer Pack / Brazil course.

## Features

- **Deposit Functionality**: Users can deposit ETH into their personal vault
- **Withdrawal Limits**: Maximum withdrawal of 0.01 ETH per transaction
- **Bank Capacity Cap**: Total contract balance is limited by a configurable cap
- **Balance Tracking**: Individual user balances tracked via mapping
- **Event Emission**: Transparency through event logs for deposits and withdrawals
- **Transaction Counters**: Tracks total number of deposits and withdrawals

## Contract Specifications

- **Solidity Version**: 0.8.26
- **License**: MIT
- **Maximum Withdrawal**: 0.01 ETH (1 * 10^16 wei)
- **Bank Cap**: Configurable at deployment

## Deployment Instructions

### Prerequisites

- Node.js and npm installed
- Hardhat or Foundry development environment
- MetaMask or similar Web3 wallet
- Testnet ETH for deployment

### Using Hardhat

1. Install dependencies:
```bash
npm install --save-dev hardhat @nomicfoundation/hardhat-toolbox
```

2. Create deployment script (`scripts/deploy.js`):
```javascript
const hre = require("hardhat");

async function main() {
  const bankCap = hre.ethers.parseEther("10"); // 10 ETH cap
  
  const KipuBank = await hre.ethers.getContractFactory("KipuBank");
  const kipuBank = await KipuBank.deploy(bankCap);
  
  await kipuBank.waitForDeployment();
  
  console.log(`KipuBank deployed to: ${await kipuBank.getAddress()}`);
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

3. Deploy to testnet:
```bash
npx hardhat run scripts/deploy.js --network sepolia
```

### Using Foundry

1. Install Foundry (if not already installed):
```bash
curl -L https://foundry.paradigm.xyz | bash
foundryup
```

2. Deploy to testnet:
```bash
forge create --rpc-url <YOUR_RPC_URL> \
  --private-key <YOUR_PRIVATE_KEY> \
  --constructor-args 10000000000000000000 \
  src/KipuBank.sol:KipuBank
```

## Deployed Contract Addresses

### Testnet
- **Network**: Sepolia Testnet
- **Address**: 0x4caa5db93539D5C644D3bf3663267E224af5B137
- **Explorer**: https://sepolia.etherscan.io/address/0x4caa5db93539D5C644D3bf3663267E224af5B137

### Mainnet
> This contract is NOT intended for mainnet deployment.

## Interacting with the Contract

### Using Remix IDE

Remix IDE is the easiest way to test and interact with the contract, especially for beginners.

#### Deployment in Remix

1. Go to [Remix IDE](https://remix.ethereum.org/)
2. Create a new file `KipuBank.sol` and paste the contract code
3. Navigate to the "Solidity Compiler" tab (left sidebar)
4. Select compiler version `0.8.26`
5. Click "Compile KipuBank.sol"
6. Go to "Deploy & Run Transactions" tab
7. Select environment:
   - **Remix VM**: For local testing (comes with test accounts and ETH)
   - **Injected Provider**: To connect MetaMask for testnet/mainnet deployment
8. Enter the `_bankCap` parameter (e.g., `10000000000000000000` for 10 ETH)
9. Click "Deploy"

#### Interacting in Remix

Once deployed, you'll see the contract instance in the "Deployed Contracts" section:

**To Deposit:**
1. In the "VALUE" field (above the deployed contract), enter the amount in Wei (e.g., `50000000000000000` for 0.05 ETH)
2. Select the unit as "Wei" or "Ether" from the dropdown
3. Click the orange `deposit` button
4. Check the transaction in the console below

**To Withdraw:**
1. Expand the `withdraw` function
2. Enter the amount in Wei (e.g., `10000000000000000` for 0.01 ETH - maximum allowed)
3. Click the orange "transact" button

**To Check Balances:**
1. Click the blue `contractBalance` button to see total contract balance
2. Expand `s_vault`, enter your address, and click "call" to see your personal balance
3. Click `s_depositsCounter` and `s_withdrawsCounter` to see transaction counts

**To View Events:**
- After each transaction, click on the transaction in the console
- Expand the "logs" section to see emitted events

#### Testing in Remix

Remix VM provides multiple test accounts with 100 ETH each:

1. Switch between accounts using the "ACCOUNT" dropdown
2. Test deposits from different accounts
3. Verify that withdrawal limits work (try withdrawing more than 0.01 ETH)
4. Test the bank cap by depositing amounts that exceed it
5. Check that users can only withdraw their own balances

### Using Etherscan/Block Explorer

1. Navigate to the contract address on the block explorer
2. Go to the "Write Contract" tab
3. Connect your Web3 wallet
4. Use the available functions:
   - `deposit()`: Send ETH to deposit (add value in the payable amount field)
   - `withdraw(uint256 _amount)`: Withdraw specified amount (max 0.01 ETH)

### Using Web3.js

```javascript
const Web3 = require('web3');
const web3 = new Web3('YOUR_RPC_URL');

const contractAddress = 'YOUR_CONTRACT_ADDRESS';
const abi = [...]; // Add contract ABI

const kipuBank = new web3.eth.Contract(abi, contractAddress);

// Deposit 0.05 ETH
await kipuBank.methods.deposit().send({
  from: yourAddress,
  value: web3.utils.toWei('0.05', 'ether')
});

// Withdraw 0.01 ETH
await kipuBank.methods.withdraw(web3.utils.toWei('0.01', 'ether')).send({
  from: yourAddress
});

// Check your balance
const balance = await kipuBank.methods.s_vault(yourAddress).call();
console.log(`Your balance: ${web3.utils.fromWei(balance, 'ether')} ETH`);

// Check contract balance
const contractBal = await kipuBank.methods.contractBalance().call();
console.log(`Contract balance: ${web3.utils.fromWei(contractBal, 'ether')} ETH`);
```

### Using Ethers.js

```javascript
const { ethers } = require('ethers');

const provider = new ethers.JsonRpcProvider('YOUR_RPC_URL');
const wallet = new ethers.Wallet('YOUR_PRIVATE_KEY', provider);

const contractAddress = 'YOUR_CONTRACT_ADDRESS';
const abi = [...]; // Add contract ABI

const kipuBank = new ethers.Contract(contractAddress, abi, wallet);

// Deposit 0.05 ETH
const depositTx = await kipuBank.deposit({
  value: ethers.parseEther('0.05')
});
await depositTx.wait();

// Withdraw 0.01 ETH
const withdrawTx = await kipuBank.withdraw(ethers.parseEther('0.01'));
await withdrawTx.wait();

// Check balances
const userBalance = await kipuBank.s_vault(wallet.address);
const contractBalance = await kipuBank.contractBalance();
```

## Contract Functions

### Public/External Functions

| Function | Type | Description |
|----------|------|-------------|
| `deposit()` | payable | Deposit ETH into your vault |
| `withdraw(uint256 _amount)` | external | Withdraw ETH from your vault (max 0.01 ETH) |
| `contractBalance()` | view | Returns total contract balance |
| `s_vault(address)` | view | Returns balance for specific address |
| `s_depositsCounter()` | view | Returns total number of deposits |
| `s_withdrawsCounter()` | view | Returns total number of withdrawals |

## Events

- `KipuBank_SuccessfullyDeposited(address user, uint256 amount)`
- `KipuBank_SuccessfullyWithdrawn(address user, uint256 amount)`

## Error Handling

The contract includes custom errors for better gas efficiency:

- `KipuBank_BankCapReached(uint256 depositCap)`: Thrown when deposit would exceed bank capacity
- `KipuBank_AmountExceedBalance(uint256 amount, uint256 balance)`: Thrown when withdrawal exceeds user balance or per-transaction limit
- `KipuBank_TransferFailed(bytes reason)`: Thrown when ETH transfer fails

## Security Considerations

- Contract uses checks-effects-interactions pattern
- Implements withdrawal limits to prevent rapid fund extraction
- Uses custom errors for gas optimization
- Emits events before external calls following CEI pattern
- No reentrancy guards (consider adding for production use)

## Testing

### Testing in Remix IDE

Remix provides an easy way to test without writing code:

**Test Scenario 1: Normal Deposit and Withdrawal**
1. Deploy contract with bank cap of `10000000000000000000` (10 ETH)
2. Deposit `50000000000000000` (0.05 ETH)
3. Check `s_vault` with your address - should show 0.05 ETH
4. Withdraw `10000000000000000` (0.01 ETH - maximum)
5. Check `s_vault` again - should show 0.04 ETH

**Test Scenario 2: Withdrawal Limit**
1. Try to withdraw `20000000000000000` (0.02 ETH)
2. Transaction should fail with `KipuBank_AmountExceedBalance` error

**Test Scenario 3: Bank Cap**
1. From Account 1, deposit 5 ETH
2. From Account 2, deposit 5 ETH
3. From Account 3, try to deposit 1 ETH
4. Should fail with `KipuBank_BankCapReached` error

**Test Scenario 4: Multiple Users**
1. Switch to different accounts in Remix
2. Have each account make deposits
3. Verify each account can only withdraw their own balance
4. Check that counters increment correctly

### Testing with Hardhat

Create comprehensive tests covering:
- Deposit functionality
- Withdrawal limits enforcement
- Bank cap validation
- Balance tracking accuracy
- Event emission
- Error conditions

Example test structure (Hardhat):
```javascript
describe("KipuBank", function () {
  it("Should accept deposits within bank cap", async function () {
    // Test implementation
  });
  
  it("Should enforce withdrawal limits", async function () {
    // Test implementation
  });
});
```

## Contributing

This is an educational project. Contributions for learning purposes are welcome:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## Author

**Magaiaia** - Ethereum Developer Pack / Brazil

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- Ethereum Developer Pack / Brazil program
- Solidity documentation and community

---

**Disclaimer**: This smart contract is provided "as is" for educational purposes only. It has not been audited and should never be used with real funds or in production environments.