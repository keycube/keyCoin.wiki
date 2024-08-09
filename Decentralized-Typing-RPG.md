## Introduction

The **Decentralized Typing RPG** is an innovative project that merges traditional role-playing game elements with typing challenges, set within a decentralized framework utilizing blockchain technology. The game provides players with a unique experience where they engage in an adventurous journey, battling enemies and completing quests, all while enhancing their typing skills.

A key feature of this game is its integration with the Ethereum blockchain, which allows for the secure and permanent storage of player progress. This includes saving critical data such as player achievements, health status, and completed quests in a tamper-proof and transparent manner. This blockchain-based storage mechanism ensures the integrity and persistence of game data, protecting it from potential loss or alteration.

The primary objective of this project is to offer an engaging and educational experience. Players navigate through a dynamic game world, facing various challenges that require proficient typing to overcome. This not only serves to entertain but also helps improve typing speed and accuracy, making the game an effective learning tool.

Furthermore, the project's use of blockchain technology provides players with practical exposure to decentralized applications (dApps). Through interactions with smart contracts, players gain firsthand experience with blockchain concepts such as transactions, gas fees, and the immutability of data. This project aims to provide both an enjoyable gaming experience and an educational introduction to the fundamentals of blockchain technology.

### Truffle, Contract Deployment, Solidity, and Ganache

In the context of blockchain development, tools like Truffle, Solidity, and Ganache play pivotal roles. This section will delve into their functions and how they interact within the development workflow, particularly in the context of deploying and testing smart contracts.

#### Truffle

Truffle is a comprehensive development framework for Ethereum. It facilitates the development, testing, and deployment of smart contracts by providing a suite of tools and features. Truffle handles compilation, linking, deployment, and binary management of smart contracts, allowing developers to focus on the business logic rather than the intricacies of blockchain interactions.

The code snippet provided under `2_deploy_contracts.js` is a migration script used by Truffle. This script automates the deployment of the `PlayerProgress` contract to the blockchain. The line `const PlayerProgress = artifacts.require("PlayerProgress");` imports the compiled contract, and `deployer.deploy(PlayerProgress);` deploys it to the network. Truffle's migration system ensures that contracts are deployed in a specific order and can be easily redeployed when necessary.

```bash

const PlayerProgress = artifacts.require("PlayerProgress");

module.exports = function(deployer) {
    deployer.deploy(PlayerProgress);
};

```

#### Solidity

Solidity is a high-level programming language designed for writing smart contracts on the Ethereum blockchain. In this project, Solidity is used to define the `PlayerProgress` contract, which manages the state and data associated with player progress in the game. The contract includes functions to save and retrieve player data such as name, health, position, completed quests, and defeated enemies.

#### Ganache

Ganache is a personal blockchain for Ethereum development that you can use to deploy contracts, develop your applications, and run tests. It provides a local blockchain environment, simulating the features of the Ethereum network, which is ideal for testing smart contracts during the development phase. By using Ganache, developers can test their contracts with zero cost and reset the state of the blockchain whenever needed, allowing for thorough debugging and development cycles.

### Interaction Between Components

1. **Truffle and Solidity**: Truffle compiles the Solidity code into bytecode that can be deployed to the Ethereum network. The migration scripts in Truffle manage the deployment of these compiled contracts.

2. **Truffle and Ganache**: During development, Truffle can deploy contracts to a Ganache instance. This allows for testing the contract interactions in a controlled environment before deploying them to a live Ethereum network.

3. **Solidity and Blockchain**: The Solidity contract defines the rules and structure of the `PlayerProgress` contract, including data storage and functions for interacting with that data. When deployed via Truffle, this contract interacts with the blockchain, storing data such as player progress and retrieving it as needed.

These components collectively streamline the development process, from writing and testing smart contracts to deploying them on the blockchain.

### Step-by-Step Guide to Initialize and Configure Your Truffle Project with Ganache

In this section, we'll guide you through setting up a new Truffle project, configuring it to work with Ganache, and deploying your smart contracts.

#### Step 1: Initialize a New Truffle Project

First, navigate to the directory where you want to create your Truffle project and run the following command:

```bash
truffle init
```

This command initializes a new Truffle project by creating the following structure:

```
├── contracts/            // Directory for Solidity contracts
├── migrations/           // Directory for deployment scripts
├── test/                 // Directory for test scripts
└── truffle-config.js     // Truffle configuration file
```

By default, the `contracts/` and `migrations/` directories will be empty. The `truffle-config.js` file is critical as it defines how Truffle interacts with different networks, including your local Ganache instance.

#### Step 2: Configure `truffle-config.js`

Open the `truffle-config.js` file in your preferred code editor. You'll need to configure it to connect to your local Ganache instance. Add the following configuration under the `networks` section:

```javascript
module.exports = {
  networks: {
    development: {
      host: "127.0.0.1",     // Localhost (127.0.0.1)
      port: 8545,            // Port where Ganache is running
      network_id: "*",       // Match any network id
    },
  },
  // Additional configurations like compilers can be added here...
};
```

This configuration tells Truffle to use the local blockchain provided by Ganache, running on `localhost` at port `8545`.

#### Step 3: Launch Ganache and Configure Your Workspace

Next, launch Ganache. If you're using the GUI version:

1. Open the Ganache application.
2. Click on **Quickstart** to start a new blockchain instance.
3. Once Ganache is running, note the RPC server details, typically `http://127.0.0.1:8545`.
4. Optionally, you can connect your Truffle project to this Ganache workspace:
   - Click on the **Settings** icon in Ganache.
   - Under the **Accounts & Keys** tab, verify the private keys for the accounts.
   - Under the **Server** tab, make sure the RPC server matches the one in your `truffle-config.js` (e.g., `http://127.0.0.1:8545`).
   - After configuration, click **Save and Restart**.

#### Step 4: Compile Your Contracts

Now that your project is configured and Ganache is running, you can compile your contracts with Truffle. In your terminal, run:

```bash
truffle compile
```

This command will compile the contracts in the `contracts/` directory, and the compiled files will be placed in the `build/contracts` directory.

Your Truffle project is now set up and ready to deploy contracts on your local Ganache blockchain.

# Linking MetaMask to Ganache

To interact with your local blockchain running on Ganache using MetaMask, follow these steps:

## Step 1: Install MetaMask

1. **Install MetaMask Extension:**  
   If you haven't already, install the MetaMask extension in your browser from the [official MetaMask website](https://metamask.io/).

2. **Create a MetaMask Account:**  
   After installation, open MetaMask and follow the instructions to create a new wallet. Make sure to securely store your seed phrase as this is your backup to recover the wallet.

## Step 2: Configure MetaMask to Use Ganache

1. **Open MetaMask:**  
   Click on the MetaMask icon in your browser's toolbar.

2. **Add a New Network:**  
   - Click on the account icon in the top right corner of MetaMask.
   - Select **Settings** from the dropdown menu.
   - Navigate to **Networks** and click on **Add Network**.

3. **Enter the Ganache Network Details:**
   - **Network Name:** Ganache  
     This is just a name to help you remember which network this is.
   - **New RPC URL:** `http://127.0.0.1:7545`  
     This is the RPC server address provided by Ganache.
   - **Chain ID:** `1337`  
     This is typically the default for Ganache. Check your Ganache settings to confirm.
   - **Currency Symbol:** ETH  
     This indicates the currency used in the network.
   - **Block Explorer URL:** (Leave this empty)

4. **Save the Network:**  
   Click **Save** to add the new network to MetaMask. You should now see "Ganache" as an available network.

## Step 3: Import Accounts from Ganache to MetaMask

1. **Open Ganache:**  
   Start Ganache and ensure your local blockchain is running.

2. **Copy a Private Key:**  
   - In Ganache, click on the key icon next to one of the accounts to reveal its private key.
   - Click **Copy** to copy the private key to your clipboard.

3. **Import the Account into MetaMask:**  
   - Open MetaMask and ensure you are connected to the "Ganache" network you added earlier.
   - Click on the account icon in the top right corner of MetaMask.
   - Select **Import Account** from the dropdown menu.
   - Paste the private key you copied from Ganache into the input field.
   - Click **Import**.

4. **Verify the Imported Account:**  
   You should now see the imported account in MetaMask with its corresponding balance from Ganache.

# Link the solidity contract and the javascript file

## Step 1: Write a solidity contract here is the one I used:

```bash
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract PlayerProgress {
    struct Player {
        string name;
        uint health;
        uint x;
        uint y;
        string[] completedQuests;
        bool[] enemiesDefeated;
    }

    mapping(address => Player) private players;

    function saveProgress(string memory playerName, uint health, uint x, uint y, string[] memory completedQuests, bool[] memory enemiesDefeated) public {
        players[msg.sender] = Player(playerName, health, x, y, completedQuests, enemiesDefeated);
    }

    function getPlayerProgress(address playerAddress) public view returns (string memory, uint, uint, uint, string[] memory, bool[] memory) {
        Player memory player = players[playerAddress];
        return (player.name, player.health, player.x, player.y, player.completedQuests, player.enemiesDefeated);
    }
}

```


This smart contract allows us to save and retrieve player progress data. The saveProgress function records the player's current state, while the getPlayerProgress function retrieves it.

## Step 2: Compiling the contract with truffle

Once the contract is written, the next step is to compile it using Truffle. This process will generate necessary files, including the ABI (Application Binary Interface) and the contract address, which are crucial for interacting with the smart contract from your frontend.

1. **Compile the contract:**

Run the following command in your terminal to compile the smart contract:

```bash 
truffle compile
```

This will compile the Solidity code and create a JSON file for each contract inside the build/contracts directory. This JSON file contains the ABI and other important information.

2. **Deploy the Contract:**

After compiling, deploy the contract to your local blockchain using Ganache:

```bash 
truffle migrate
```

This command will deploy your contract to the network and output the contract address. The contract address and ABI are necessary to interact with the contract from your frontend (JavaScript code).

3. **Retrieve the ABI and Contract Address:**

- Open the JSON file corresponding to your contract in the build/contracts directory.
- Copy the ABI and contract address from the JSON file.
- Paste these values into your script.js file for use in interacting with the smart contract.

```javascript 
const contractABI = /* ABI from JSON file */; const contractAddress = 'Your Contract Address Here'; 
```

This process links the Solidity smart contract to your JavaScript code, enabling you to save and load player progress on the blockchain.



