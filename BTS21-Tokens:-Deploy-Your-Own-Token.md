## Tutorial: Deploying a Token on Bitnet using Remix

### Prerequisites
- Basic understanding of tokens and blockchain
- [Remix 🔗](https://remix.ethereum.org/)

### Step 1: Create Your Token Contract
1. Go to Remix using the provided link.
2. Click the "+" button to create a new file named `MyToken.sol`.
3. Copy and paste the following code into the file:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.18;

// Import the BTS21 standard from Bitnet's GitHub repository
import "https://raw.githubusercontent.com/BitnetMoney/contract-standards/main/bts21/bts21.sol";

contract MyToken is BTS21 {
    constructor() BTS21("MyToken", "MTK", 18, 1000000) {
        // Mint initial supply to the deployer
        _mint(msg.sender, 1000000 * 10 ** uint256(decimals()));
    }
}
```

### Step 2: Compile and Deploy
1. Click the "Solidity Compiler" tab on the left.
2. Select "0.8.18" from the "Compiler" dropdown.
3. Click the "Compile MyToken.sol" button.

### Step 3: Deploy to Bitnet
1. Switch to the "Deploy & Run Transactions" tab.
2. Choose "Injected Web3" for MetaMask.
3. In the "Deployed Contracts" section, select your token contract.
4. Click the "Deploy" button.

### Step 4: Interact with Your Token
1. After deployment, you'll see your contract details.
2. You can now interact with your token using the provided functions.

Congratulations! You've successfully deployed a token based on the BTS21 standard, which includes additional functionalities, on Bitnet using Remix. Make sure to test your contract and explore Bitnet's resources for more information.
