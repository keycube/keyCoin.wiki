## Introduction

This project involves developing and deploying a simple voting contract using Solidity on the Ethereum blockchain. The contract will allow users to vote for different candidates, and the results will be securely recorded on the blockchain. The setup process involves using Truffle for development, Ganache for testing, and Node.js and npm for managing dependencies.

## Prerequisites

Before you begin, ensure you have the following installed on your machine:
- **Node.js and npm**
- **Truffle**
- **Ganache**

## Step-by-Step Setup

### Step 1: Install Node.js and npm

If you don’t already have Node.js and npm installed, you can download and install them from the [official Node.js website](https://nodejs.org/). Verify the installation by running:

```bash
node -v
npm -v
```

### Step 2: Install Truffle and Ganache

Install Truffle Globally
Install Truffle globally using npm:

```bash
npm install -g truffle
```

### Step 3: Create a New Truffle Project

Create a new directory for your project and navigate into it:

```bash
mkdir voting-contract
cd voting-contract
```
Initialize a new Truffle project:

```bash
truffle init
```
### Step 4: Create the Voting Contract

Navigate to the contracts directory and create a new file called Voting.sol:

```bash
cd contracts
touch Voting.sol
```
Open Voting.sol and add the following Solidity code for a simple voting contract:

```bash
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract Voting {
    struct Candidate {
        uint id;
        string name;
        uint voteCount;
    }

    mapping(uint => Candidate) public candidates;
    mapping(address => bool) public voters;
    uint public candidatesCount;

    event VotedEvent(uint indexed candidateId);

    constructor() {
        addCandidate("Alice");
        addCandidate("Bob");
    }

    function addCandidate(string memory _name) private {
        candidatesCount++;
        candidates[candidatesCount] = Candidate(candidatesCount, _name, 0);
    }

    function vote(uint _candidateId) public {
        require(!voters[msg.sender], "You have already voted.");
        require(_candidateId > 0 && _candidateId <= candidatesCount, "Invalid candidate ID.");

        voters[msg.sender] = true;
        candidates[_candidateId].voteCount++;

        emit VotedEvent(_candidateId);
    }
}

```
### Step 5: Compile the Smart Contract

Navigate back to the root directory of the project and compile the smart contract using Truffle:

```bash
cd ..
truffle compile
```

### Step 6: Configure Truffle for Ganache

Edit the truffle-config.js file to configure the connection to the local Ganache blockchain:

```bash
module.exports = {
  networks: {
    development: {
      host: "127.0.0.1",
      port: 7545,
      network_id: "*", // Match any network id
    },
  },
  compilers: {
    solc: {
      version: "0.8.0", // Fetch exact version from solc-bin
    },
  },
};

```












