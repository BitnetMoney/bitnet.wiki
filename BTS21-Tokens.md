# BTS21 Token Standard

BTS21 is an extension of the BTS20 token standard with additional functionalities aimed at enhancing security, control, and interoperability within the Ethereum ecosystem. This standard provides a set of guidelines for creating and interacting with BTS21-compliant tokens.

## Table of Contents

- [Introduction](#introduction)
- [Key Differences from BTS20](#key-differences-from-bts20)
- [Enhanced Security with ReentrancyGuard and Ownable](#enhanced-security-with-reentrancyguard-and-ownable)
- [New Standard Functionalities](#new-standard-functionalities)
  - [Freeze Account Functionality](#freeze-account-functionality)
  - [Oracle Price Variable](#oracle-price-variable)
  - [Oracle Management](#oracle-management)
  - [Ownership Transfer and Renouncement](#ownership-transfer-and-renouncement)
- [Importing BTS21 into Contracts](#importing-bts21-into-contracts)
- [Conclusion](#conclusion)

## Introduction

The BTS21 token standard is an improvement over the existing BTS20 standard, designed to address the evolving needs of decentralized applications and DeFi protocols. It incorporates new features that enhance token control, usability, and integration with external services.

## Key Differences from BTS20

1. **Freeze Account Functionality:** BTS21 introduces a `freezeAccount` function, allowing token administrators to freeze or unfreeze accounts. Tokens held by frozen accounts cannot be transferred, enhancing security against unauthorized activities.

2. **Oracle Price Variable:** BTS21 includes an `oraclePrice` variable that enables DeFi protocols to utilize an external oracle's price for determining token prices.

3. **Oracle Management:** BTS21 introduces the ability to add and remove oracle addresses, allowing designated oracles to manage the `oraclePrice` variable.

4. **Ownership Transfer and Renouncement:** The new standard offers functions for transferring ownership and renouncing ownership of the token contract, giving the original deployer greater control over the contract's future management.

## Enhanced Security with ReentrancyGuard and Ownable

BTS21 is designed with enhanced security in mind. It incorporates the ReentrancyGuard and Ownable functionalities directly, providing a solid foundation to protect against reentrancy attacks and to manage contract ownership securely. This makes BTS21 more robust compared to both the traditional ERC20 and BTS20 standards.

ReentrancyGuard prevents reentrancy attacks, where malicious actors repeatedly call a contract's function before the previous invocations are completed. This prevents attackers from taking advantage of recursive calls and ensures that functions complete before new ones are invoked.

Ownable ensures that the contract's ownership is well-defined and controlled. It allows the contract owner to perform administrative tasks and secure functions while transferring or renouncing ownership when needed. This provides a level of control and accountability crucial for decentralized applications.

## New Standard Functionalities

### Freeze Account Functionality

The `freezeAccount` function allows the owner of the BTS21 contract to freeze or unfreeze specific token holder accounts. When an account is frozen, all token transfers from or to that account are blocked. This functionality is particularly useful to prevent unauthorized activities and mitigate potential security risks within the ecosystem.

#### Potential Applications

- **Security Enhancements:** Decentralized applications can use this functionality to quickly respond to security threats by freezing accounts suspected of engaging in malicious activities.

- **Compliance:** Token issuers can adhere to regulatory requirements by freezing accounts associated with suspicious or illegal activities.

### Oracle Price Variable

The `oraclePrice` variable provides an external reference for the price of the BTS21 token. This value is set externally by an oracle, allowing DeFi protocols to obtain accurate real-time token prices for various use cases.

#### Potential Applications

- **DeFi Protocols:** DeFi projects can use the `oraclePrice` variable to accurately determine token prices for liquidity provisioning, lending, borrowing, and trading.

- **Stablecoins:** Stablecoin projects can use the `oraclePrice` to establish their token's value against a specific external asset or index.

### Oracle Management

BTS21 introduces the ability to manage oracle addresses using the `addOracle` and `removeOracle` functions. An oracle address can be added to grant the authority to change the `oraclePrice` variable, and this authority can be revoked by removing the oracle status.

#### Potential Applications

- **External Price Oracles:** Projects requiring real-time asset prices can designate trusted oracles to manage the `oraclePrice` variable, ensuring accurate pricing for token-based operations.

### Ownership Transfer and Renouncement

BTS21 introduces two functions for ownership management: `transferOwnership` and `renounceOwnership`. The `transferOwnership` function allows the current owner to transfer ownership to another address, while `renounceOwnership` allows the current owner to relinquish ownership entirely.

#### Potential Applications

- **Project Handover:** In the case of collaboration or handover, the owner can use `transferOwnership` to ensure a seamless transition of control over the contract to another address.

- **Decentralization:** By using `renounceOwnership`, the owner can effectively decentralize control over the token contract, aligning with the principles of blockchain technology.

## Importing BTS21 into Contracts

To import and utilize the BTS21 token standard in your smart contracts, follow these steps:

1. In your contract file, use the following import statement to access the BTS21 standard:

```solidity
   import "https://raw.githubusercontent.com/BitnetMoney/contract-standards/bts21/bts21.sol";
```

2. Inherit from the BTS21 contract in your contract's inheritance list:

```solidity
   contract MyToken is BTS21 {
       // Your contract's code here
   }
```

3. You can now use the functionalities provided by the BTS21 standard within your contract.

## Conclusion

The BTS21 token standard enhances the capabilities of the BTS20 standard by introducing new functionalities that improve security, control, and integration possibilities for tokens in the Ethereum ecosystem. Developers can seamlessly integrate these features into their projects to create more robust and versatile decentralized applications.
