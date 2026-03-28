# CryptoBank

This project is a Solidity learning example that implements a simple multi-user Ether bank. Users can deposit and withdraw Ether, while an administrator can modify the maximum balance allowed per user.

## Project Purpose

The goal of this project is educational. It demonstrates how to manage user balances with mappings, how to receive and send Ether, how to apply access control with modifiers, and how to follow the Checks-Effects-Interactions pattern during withdrawals.

## Project Structure

```text
CryptoBank/
|- contracts/
|  |- CryptoBank.sol
|- .gitignore
`- readme.md
```

## Smart Contract

The main contract is [`contracts/CryptoBank.sol`](./contracts/CryptoBank.sol).

It includes:

- A configurable `maxBalance`
- An `admin` address with special permissions
- A `userBalance` mapping to track each user's deposited Ether
- Deposit and withdrawal functions
- Events for deposits and withdrawals
- An admin-only function to update the balance limit

## Solidity Version

The contract uses:

```solidity
pragma solidity 0.8.24;
```

Use compiler version `0.8.24`.

## Contract Rules

The contract is built around these rules:

- It supports multiple users
- Users can deposit Ether
- Users can only withdraw their own deposited Ether
- Each user has a maximum allowed balance
- The admin can modify that maximum balance

## State Variables

The contract stores:

- `maxBalance`: maximum Ether balance allowed per user
- `admin`: administrator address
- `userBalance`: mapping of user address to deposited Ether amount

## Events

The contract emits:

- `EtherDeposit(address user_, uint256 etheramount_)`
- `EtherWithdraw(address user_, uint256 etheramount_)`

These events help track deposits and withdrawals on-chain.

## Constructor

The constructor requires:

```solidity
constructor(uint256 maxBalance_, address admin_)
```

Parameters:

- `maxBalance_`: maximum balance each user can hold in the contract
- `admin_`: address allowed to modify the maximum balance

## Main Functions

### `depositEther()`

```solidity
function depositEther() external payable
```

Behavior:

- Accepts Ether from the caller
- Adds the deposited amount to `userBalance[msg.sender]`
- Reverts if the caller's new balance would exceed `maxBalance`
- Emits `EtherDeposit`

### `withdrawEther(uint256 amount_)`

```solidity
function withdrawEther(uint256 amount_) external
```

Behavior:

- Lets a user withdraw part or all of their deposited Ether
- Reverts if the requested amount is greater than the user's balance
- Updates state before sending Ether
- Uses low-level `call` to transfer Ether
- Emits `EtherWithdraw`

This function follows the Checks-Effects-Interactions pattern:

1. Check that the user has enough balance
2. Update the internal balance
3. Transfer Ether to the user

### `modifyMaxBalance(uint256 newMaxBalance_)`

```solidity
function modifyMaxBalance(uint256 newMaxBalance_) external onlyAdmin
```

Behavior:

- Can only be called by the admin
- Updates the maximum allowed user balance

## Access Control

The contract uses an `onlyAdmin` modifier:

```solidity
require(msg.sender == admin, "You are not allowed");
```

This restricts `modifyMaxBalance(...)` to the administrator only.

## How to Use in Remix

1. Open [Remix IDE](https://remix.ethereum.org/).
2. Create or open a workspace.
3. Add the file `contracts/CryptoBank.sol`.
4. Open the **Solidity Compiler** tab.
5. Select compiler version `0.8.24`.
6. Compile `CryptoBank.sol`.
7. Open the **Deploy & Run Transactions** tab.
8. Deploy the contract with:
   - a `maxBalance_` value in wei
   - an `admin_` address
9. To test deposits:
   - set an Ether amount in Remix
   - call `depositEther()`
10. To test withdrawals:
   - call `withdrawEther(amount_)` with the amount in wei
11. To test admin controls:
   - use the admin account
   - call `modifyMaxBalance(newMaxBalance_)`

## Example

If:

- `maxBalance` is set to `5 ether`
- User A deposits `3 ether`
- User A deposits `2 ether`

Then:

- `userBalance[UserA]` becomes `5 ether`

If User A tries to deposit `1 ether` more:

- the transaction reverts because the user would exceed `maxBalance`

If User A later withdraws `2 ether`:

- `userBalance[UserA]` becomes `3 ether`
- User A can deposit again as long as the new balance does not exceed the limit

## Important Notes

- This project is for learning purposes only.
- `maxBalance` is enforced per user, not as a total bank-wide balance.
- The contract uses low-level `call`, which is common in Solidity but must be handled carefully.
- Although the withdrawal logic follows Checks-Effects-Interactions, this is still a minimal educational example and not a production-ready banking system.
- Production use would require more security review, testing, and likely reentrancy protection.

## What You Can Learn From This Project

- How to store balances with mappings
- How payable deposits work
- How users withdraw Ether from a contract
- How to emit events for financial actions
- How modifiers can enforce admin permissions
- Why withdrawal logic should follow secure interaction patterns

## License

This project uses the license declared in the source code:

`LGPL-3.0-only`
