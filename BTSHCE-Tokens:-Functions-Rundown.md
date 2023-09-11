## BTSHCE Token Standard - Contract Functions

The BTSHCE (Bitnet Token Standard for High Compliance Environments) contract is a versatile token standard that incorporates features like ownership transfer, taxation, freezing of accounts, and role-based access control. Below is a detailed overview of the contract's key functions and features:

---

### 1. **Token Metadata and State Variables:**

- `name`, `symbol`, `decimals`: Metadata for the token's name, symbol, and decimal places.
- `totalSupply`: Total supply of tokens.
- `taxRate`: Tax rate for token transfers.
- `taxWallet`: Address where tax amounts are collected.
- `paused`: State variable to pause/unpause contract operations.
- `owner`: Address of the contract owner.
- `proposedNewOwner`: Address proposed as the new owner.
- `ownershipTransferProposedTime`: Timestamp when ownership transfer was proposed.
- `ownershipTransferTimeLock`: Time lock duration for ownership transfer.

### 2. **Events:**

The contract emits various events to track important activities:

- `OwnershipTransferred`: When ownership is transferred.
- `OwnershipTransferProposed`: When a new owner is proposed.
- `OwnershipTransferCancelled`: When an ownership transfer is canceled.
- `TaxRateChanged`: When the tax rate is updated.
- `TaxWalletChanged`: When the tax wallet address is changed.
- `TaxFreeStatusChanged`: When an account's tax-free status changes.
- `AccountFrozen`: When an account is frozen/unfrozen.
- `AccountWhitelisted`: When an account is whitelisted/unwhitelisted.
- `RoleAssigned`: When a role is assigned to an address.
- `RoleRevoked`: When a role is revoked from an address.
- `TokensMinted`: When tokens are minted.
- `TokensBurned`: When tokens are burned.
- `Paused`: When the contract is paused.
- `Unpaused`: When the contract is unpaused.
- `ContractDestroyed`: When the contract is self-destructed.
- `Transfer`: Standard BTS20 transfer event.
- `Approval`: Standard BTS20 approval event.
- `BatchTaxFreeStatusChanged`: When tax-free status is changed in batch.
- `BatchFreezeStatusChanged`: When freeze status is changed in batch.
- `BatchWhitelistStatusChanged`: When whitelist status is changed in batch.
- `BatchTokensMinted`: When tokens are minted in batch.
- `BatchTokensBurned`: When tokens are burned in batch.

### 3. **Modifiers:**

The contract uses modifiers to restrict access to specific functions:

- `onlyOwner()`: Allows only the owner to call a function.
- `notFrozen()`: Ensures the caller's account is not frozen.
- `onlyManagers()`: Allows managers or the owner to call a function.
- `onlyTreasurers()`: Allows treasurers or the owner to call a function.
- `onlyWhitelisters()`: Allows whitelisters or the owner to call a function.
- `whenNotPaused()`: Ensures that the contract is not paused.

### 4. **Constructor:**

- Initializes the token with a name, symbol, decimals, and an initial supply.
- Sets the owner as the deployer.
- Initializes the total supply and the owner's balance.

### 5. **Token Transfer Functions:**

- `balanceOf(address account)`: Returns the balance of an account.
- `transfer(address recipient, uint256 amount)`: Transfers tokens between accounts.
- `allowance(address tokenOwner, address spender)`: Returns the spending allowance for a spender.
- `approve(address spender, uint256 amount)`: Approves a spender to spend a certain amount.
- `transferFrom(address sender, address recipient, uint256 amount)`: Transfers tokens on behalf of the owner.

### 6. **Ownership Management Functions:**

- `proposeOwnershipTransfer(address _newOwner)`: Proposes a new owner for the contract.
- `confirmOwnershipTransfer()`: Confirms ownership transfer after a time lock.
- `cancelOwnershipTransfer()`: Cancels ownership transfer before the time lock.

### 7. **Pause and Self-Destruct Functions:**

- `pauseContract()`: Pauses the contract, disabling all functions.
- `unpauseContract()`: Unpauses the contract, enabling all functions.
- `selfDestruct()`: Destroys the contract, irreversibly.

### 8. **Taxation and Tax Wallet Functions:**

- `setTaxRate(uint256 _newRate)`: Sets the tax rate for token transfers.
- `setTaxWallet(address _newWallet)`: Sets the tax wallet address.
- `setTaxFreeAddress(address _account, bool _status)`: Sets an account as tax-free or not.

### 9. **Freezing and Whitelisting Functions:**

- `setWhitelistStatus(address _account, bool _status)`: Whitelists or unwhitelists an account.
- `setFreezeStatus(address _account, bool _status)`: Freezes or unfreezes an account.

### 10. **Role Management Functions:**

- `addManager(address _account)`: Adds an address to the manager role.
- `removeManager(address _account)`: Removes an address from the manager role.
- `addTreasurer(address _account)`: Adds an address to the treasurer role.
- `removeTreasurer(address _account)`: Removes an address from the treasurer role.
- `addWhitelister(address _account)`: Adds an address to the whitelister role.
- `removeWhitelister(address _account)`: Removes an address from the whitelister role.

### 11. **Batch Functions:**

- `batchSetTaxFreeAddresses(address[] memory accounts, bool[] memory statuses)`: Sets tax-free status for multiple accounts in batch.
- `batchSetFreezeStatuses(address[] memory accounts, bool[] memory statuses)`: Sets freeze status for multiple accounts in batch.
- `batchSetWhitelistStatuses(address[] memory accounts, bool[] memory statuses)`: Sets whitelist status for multiple accounts in batch.
- `batchMint(address[] memory accounts, uint256[] memory amounts)`: Mints tokens to multiple accounts in batch.
- `batchBurn(address[] memory accounts, uint256[] memory amounts)`: Burns tokens from multiple accounts in batch.
- `batchCancelOwnershipTransfers(address[] memory _newOwners)`: Cancels ownership transfers for multiple addresses in batch.

---

The BTSHCE contract offers a comprehensive set of functions for managing tokens, roles, taxation, and contract operations. It's designed to be flexible and secure, making it suitable for a wide range of use cases.
