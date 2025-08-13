# StakingApp

StakingApp is a smart contract in Solidity that allows users to **stake a fixed amount of ERC20 tokens** and receive **ETH rewards** after a defined period.

It includes a `StakingToken` contract and a full suite of **automated tests using Foundry** to validate the functionality.

---

## 📜 Features

- **Fixed staking amount**: configurable at deployment (`fixedStakingAmount`).
- **ETH rewards** (`rewardPerPeriod`) distributed at the end of each `stakingPeriod`.
- **Single deposit per user** (prevents multiple concurrent stakes).
- **Token withdrawal at any time**.
- **Access control** using `Ownable` for administrative functions.
- **Comprehensive tests** using Foundry (`forge-std/Test.sol`).

---

## 🛠 Technologies Used

- [Solidity ^0.8.28](https://soliditylang.org/)
- [OpenZeppelin Contracts](https://github.com/OpenZeppelin/openzeppelin-contracts)
- [Foundry](https://book.getfoundry.sh/) for development and testing

---

## 📂 Project Structure

```
.
├── src/
│   ├── StakingApp.sol        # Main staking contract
│   └── StakingToken.sol      # ERC20 token for staking
├── test/
│   ├── StakingAppTest.sol    # Staking contract tests
│   └── StakingTokenTest.sol  # Token contract tests
└── lib/
    └── openzeppelin-contracts
```

---

## ⚙️ Installation

1. **Clone the repository**
```bash
git clone https://github.com/PVProu/StakingApp.git
cd StakingApp
```

2. **Install dependencies**
```bash
forge install OpenZeppelin/openzeppelin-contracts
```

---

## 🧪 Running Tests

To run all tests:
```bash
forge test
```

To see detailed logs:
```bash
forge test -vv
```

---

## 🚀 Deployment

Example deployment with custom parameters:
```solidity
stakingToken = new StakingToken("StakingToken", "STK");
stakingApp = new StakingApp(
    address(stakingToken),
    ownerAddress,
    stakingPeriod,       // in seconds
    fixedStakingAmount,  // required tokens
    rewardPerPeriod      // reward in ETH
);
```

---

## 🔒 Security

- Uses `Ownable` to restrict administrative functions.
- Limits one deposit per user to prevent abuse.
- Validates the exact staking amount.
- Requires enough ETH balance to pay rewards.

---

## 📜 License

This project is licensed under the **MIT License**.

