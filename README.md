# MyOptimismToken.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.17;

/// @title MyOptimismToken - Simple ERC-20 ready for Remix deployment on Optimism
/// @notice Owner-mintable, burnable, pausable ERC-20 with optional cap.
/// @dev Uses OpenZeppelin contracts imported from raw GitHub URLs so Remix can fetch them.
import "https://raw.githubusercontent.com/OpenZeppelin/openzeppelin-contracts/v4.9.3/contracts/token/ERC20/ERC20.sol";
import "https://raw.githubusercontent.com/OpenZeppelin/openzeppelin-contracts/v4.9.3/contracts/token/ERC20/extensions/ERC20Burnable.sol";
import "https://raw.githubusercontent.com/OpenZeppelin/openzeppelin-contracts/v4.9.3/contracts/security/Pausable.sol";
import "https://raw.githubusercontent.com/OpenZeppelin/openzeppelin-contracts/v4.9.3/contracts/access/Ownable.sol";

contract MyOptimismToken is ERC20, ERC20Burnable, Pausable, Ownable {
    /// @notice cap in base units (includes decimals). If 0 => no cap.
    uint256 public immutable cap;

    /// @param name_ token name
    /// @param symbol_ token symbol
    /// @param initialSupply_ initial supply minted to deployer (in base units: amount * 10**decimals)
    /// @param cap_ maximum total supply in base units. Set to 0 for no cap.
    constructor(
        string memory name_,
        string memory symbol_,
        uint256 initialSupply_,
        uint256 cap_
    ) ERC20(name_, symbol_) {
        cap = cap_;
        if (initialSupply_ > 0) {
            require(cap == 0 || initialSupply_ <= cap, "initial exceeds cap");
            _mint(msg.sender, initialSupply_);
        }
    }

    /// @notice Mint tokens to an address. Only owner.
    /// @param to recipient
    /// @param amount amount in base units
    function mint(address to, uint256 amount) external onlyOwner {
        require(amount > 0, "amount 0");
        require(cap == 0 || totalSupply() + amount <= cap, "cap exceeded");
        _mint(to, amount);
    }

    /// @notice Pause transfers. Only owner.
    function pause() external onlyOwner {
        _pause();
    }

    /// @notice Unpause transfers. Only owner.
    function unpause() external onlyOwner {
        _unpause();
    }

    /// @dev Enforce pausability on transfers
    function _beforeTokenTransfer(address from, address to, uint256 amount)
        internal
        override
    {
        super._beforeTokenTransfer(from, to, amount);
        require(!paused(), "token transfer while paused");
    }

    // decimals() defaults to 18 in OpenZeppelin ERC20. Override if you want different decimals.
}
MyOptimismToken.sol
```markdown
# MyOptimismToken — ERC-20 Remix deployment guide for Optimism

This package contains:
- `MyOptimismToken.sol` — ERC-20 token: owner-mintable, burnable, pausable, optional cap.

Quick summary:
- Paste `MyOptimismToken.sol` into Remix.
- Compile with Solidity 0.8.17 (or compatible 0.8.x).
- Deploy using MetaMask configured for the Optimism network (mainnet: chainId 10) or an Optimism testnet (see Optimism docs).

Preparation
1. Install MetaMask and unlock it.
2. Add the Optimism network to MetaMask:
   - Optimism Mainnet:
     - Chain ID: 10
     - RPC URL: use the official Optimism RPC (for example: `https://mainnet.optimism.io`) or a reputable provider (Alchemy/Infura/Blast). Always verify the RPC URL from Optimism docs.
     - Currency: ETH (or OP depending on the wallet display)
   - For testing, use the official Optimism testnet RPC and chain ID provided in Optimism docs (e.g., OP Goerli historically used chainId 420; verify current recommended testnets in docs).
3. Ensure the deployer account has sufficient ETH on Optimism to cover gas.

Compile in Remix
1. Open https://remix.ethereum.org.
2. Create a new file `MyOptimismToken.sol` and paste the contract above.
3. In the "Solidity Compiler" plugin:
   - Select compiler version 0.8.17 (or an exact 0.8.x matching the pragma and OZ imports).
   - Enable Optimization (recommended) with 200 runs.
   - Click "Compile MyOptimismToken.sol".
   - If Remix fails to fetch OpenZeppelin imports, pick a compiler version matching the OZ tag or copy the required OZ contracts into Remix as separate files.

Constructor arguments (when deploying)
- name_ (string) — token name, e.g. "MyOptimismToken"
- symbol_ (string) — token symbol, e.g. "MOPT"
- initialSupply_ (uint256) — initial minted amount to deployer, expressed in base units (includes decimals).
  - Example: for 1,000 tokens with 18 decimals use `1000` followed by 18 zeros = `1000000000000000000000`.
- cap_ (uint256) — maximum total supply in base units. Use `0` for no cap. If set, initialSupply_ must be <= cap_.

Example constructor values
- name_: "MyOptimismToken"
- symbol_: "MOPT"
- initialSupply_: `1000000000000000000000` (1,000 tokens with 18 decimals)
- cap_: `10000000000000000000000` (10,000 tokens cap) or `0` for no cap

Deploy with MetaMask (Injected Provider)
1. In Remix, open "Deploy & Run Transactions".
2. Set Environment to "Injected Provider - MetaMask".
3. Connect Remix to MetaMask when prompted; ensure MetaMask is set to the Optimism network and the correct account.
4. Choose `MyOptimismToken` in the contract dropdown.
5. Fill constructor arguments as above.
6. Click "Deploy". Confirm the transaction in MetaMask and wait for confirmation on Optimism.

Post-deploy actions
- From the deployed contract in Remix (Deployed Contracts section) you can call:
  - mint(to, amount) — owner only (amount in base units)
  - burn(amount) — any holder can burn their tokens
  - pause() / unpause() — owner only
  - transfer(...) / approve(...) — standard ERC-20 functions
- Remember amounts are in base units (i.e., include decimals).

Verify contract on block explorer
- Copy the deployed contract address and verify on Optimism's block explorer (e.g., Optimistic Etherscan). Choose the same compiler version and optimizer settings used in Remix.
- If verification requires a flattened file, I can generate one for you.

Security & production recommendations
- Test deployments on an Optimism testnet before mainnet.
- Consider using a multisig (Gnosis Safe) or timelock for owner privileges in production.
- Use hardware wallets for the deployer account if deploying mainnet.
- If you need permit (EIP-2612), token vesting, governance, or other features, I can add them.

Troubleshooting
- "Wrong Network" in MetaMask: re-check Chain ID and selected network.
- Remix import errors: use a compiler matching the OpenZeppelin tag, or paste OZ sources locally.
- Insufficient gas / RPC issues: ensure you have ETH on Optimism and use a reliable RPC provider.

Extras I can provide
- Flattened contract for explorer verification.
- Hardhat deployment script (with example .env and Optimism RPC).
- Add EIP-2612 permit or other token extensions.
- Step-by-step live walkthrough while you deploy on testnet.

```
