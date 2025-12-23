🚀 Decentralized Crowdfunding Platform (Education-Focused)
📌 Project Overview

This project is a decentralized crowdfunding platform built using Ethereum smart contracts and a React.js frontend, designed specifically around education-based fundraising.

Traditionally, crowdfunding platforms like GoFundMe or Kickstarter rely on centralized systems and real-world fiat currencies such as dollars or euros. While effective, these platforms require users to trust a central authority to manage funds, handle refunds, and ensure fairness.

Our project explores an alternative approach using blockchain technology, where trust is replaced by transparent, self-executing smart contracts. Instead of real money, the platform uses test Ether (ETH) on a local Hardhat Ethereum network, making it safe for development, experimentation, and learning.

Crowdfunding is a method of raising funds where multiple people contribute small amounts of money to support a specific cause or project.

We chose education as the core theme because it is a meaningful and socially impactful domain, where transparency and trust are especially important. This project demonstrates how blockchain can improve accountability in such systems while remaining easy to understand for beginners.

🧠 How the Project Works (High Level)

A campaign creator submits a fundraising request with a goal and deadline.

Donors contribute ETH to the campaign.

Funds are securely stored inside the smart contract.

After the deadline:

If the goal is met → funds are sent to the creator.

If the goal is not met → donors can withdraw refunds.

All logic is enforced automatically by the smart contract.

No central authority. No manual intervention. No real money involved.

🏗️ System Architecture

Blockchain: Ethereum (Hardhat Local Network)

Smart Contract: Written in Solidity (core logic and rules)

Frontend: React.js (user interface)

Interaction Layer: Hardhat + JSON-RPC (contract communication)

⚙️ Tech Stack
🧩 Blockchain & Smart Contracts

Solidity – Smart contract language

Ethereum – Blockchain platform

Hardhat – Local Ethereum development environment

🎨 Frontend

React.js – User interface

JavaScript (ESM) – Application logic

🛠️ Development Tools

Node.js – Runtime environment

npm / npx – Package and script management

Hardhat Node – Local blockchain with test accounts and ETH

✨ Features

Decentralized Crowdfunding
No centralized authority controls funds or campaign outcomes.

Campaign Creation
Create campaigns with a title, description, goal amount, and deadline.

Education-Focused Use Case
Designed around educational fundraising to highlight transparency and trust.

Secure Donations
Donations are locked in the smart contract until the campaign ends.

Automatic Campaign Evaluation
Smart contract decides success or failure after the deadline.

Fair Fund Distribution

Successful campaign → funds sent to creator.

Failed campaign → contributors can withdraw refunds.

Transparent Fund Tracking
Campaign details and balances are visible and verifiable.

Local Blockchain Environment
Uses test ETH on Hardhat — no real money involved.

Simple User Interface
Easy interaction through a React-based frontend.

🧾 Smart Contract Logic

Key smart contract functions:

createCampaign()
Creates a new fundraising campaign with a goal and deadline.

donate()
Accepts and securely holds ETH contributions.

finalizeCampaign()
Checks whether the funding goal is reached after the deadline.

withdrawRefund()
Allows donors to withdraw funds if the campaign fails.

🧪 Development Environment

This project runs entirely on a local Hardhat blockchain:

20 pre-funded test accounts

Fake/test ETH for safe experimentation

Instant transactions

No external wallet required

🎯 Project Goals

Understand how decentralized applications (dApps) work

Learn smart contract development with Solidity

Explore blockchain-based alternatives to traditional crowdfunding

Build a full-stack Web3 project using modern tools

📎 Notes

This project does not use real money

ETH used is test ETH only

Designed for learning, experimentation, and demonstrationition deploy --network sepolia ignition/modules/Counter.ts
```
