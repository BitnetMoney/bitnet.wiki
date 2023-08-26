## Bitnet Token Standard 21 (BTS21) - Contract Functions

The Bitnet Token Standard 21 (BTS21) contract is an extension of the Bitnet Token Standard 20 (BTS20), which offers enhanced functionalities beyond the traditional ERC20 standard. BTS21 incorporates advanced features including token transfers, approvals, optional account freezing, and oracle management. This document provides an overview of the contract's main components and the functions it offers, building upon the foundation of BTS20.

---

1. **Token Metadata and State Variables:**
   - `_tokenName`, `_tokenSymbol`, `_tokenDecimals`: Metadata for the token's name, symbol, and decimals.
   - `_tokenTotalSupply`: Total supply of tokens.
   - `_balances`: Mapping of addresses to their token balances.
   - `_allowances`: Mapping of addresses to their approved spending allowances.
   - `_frozenAccounts`: Mapping of addresses to their frozen status.
   - `_oracles`: Mapping of addresses to their oracle status.
   - `oraclePrice`: Oracle price for the token.
   - `_owner`: Address of the contract owner.
   - `_notEntered`: State variable to prevent reentrant calls.
   - `_freezeEnabled`: State variable to enable/disable account freezing.
   - `enableFreezeOnDeployment`: Parameter to enable or disable account freezing on deployment.

2. **Events:**
   - `Transfer`: Fired when tokens are transferred.
   - `Approval`: Fired when an allowance is approved.
   - `FrozenAccount`: Fired when an account is frozen/unfrozen.
   - `OracleAdded`: Fired when an oracle is added.
   - `OracleRemoved`: Fired when an oracle is removed.

3. **Modifiers:**
   - `onlyOwner()`: Restricts access to the contract owner.
   - `nonReentrant()`: Prevents reentrant calls.
   - `onlyOracle()`: Restricts access to oracles.

4. **Constructor:**
   - Initializes the token with an initial supply and default freeze state.
   - `_owner` is set to the deployer's address.
   - `_freezeEnabled` is set to enable or disable freezing on deployment.
   - `enableFreezeOnDeployment` is used to determine whether account freezing is enabled or not.

5. **Owner Management Functions:**
   - `owner()`: Returns the contract owner's address.
   - `isOwner()`: Checks if the caller is the owner.
   - `renounceOwnership()`: Allows the owner to renounce ownership.
   - `transferOwnership(address newOwner)`: Allows the owner to transfer ownership.

6. **Token Transfer Functions:**
   - `balanceOf(address account)`: Returns the balance of an account.
   - `transfer(address recipient, uint256 amount)`: Transfers tokens between accounts.
   - `approve(address spender, uint256 amount)`: Approves an allowance for a spender.
   - `transferFrom(address sender, address recipient, uint256 amount)`: Transfers tokens on behalf of the owner.
   - `increaseAllowance(address spender, uint256 addedValue)`: Increases the allowance for a spender.
   - `decreaseAllowance(address spender, uint256 subtractedValue)`: Decreases the allowance for a spender.

7. **Account Freezing Functions:**
   - `freezeAccount(address account, bool isFrozen)`: Allows the owner to freeze/unfreeze an account.
   - `disableFreezing()`: Disables the ability to freeze accounts.

8. **Oracle Functions:**
   - `setOraclePrice(uint256 price)`: Allows an oracle to set the oracle price.
   - `addOracle(address oracle)`: Allows the owner to add an oracle.
   - `removeOracle(address oracle)`: Allows the owner to remove an oracle.
   - `isOracle(address account)`: Checks if an address is an oracle.
