🔗 Blockchain-Based Marketplace with INR-Equivalent Tokenization
> A decentralized e-commerce platform that solves cryptocurrency volatility using a custom INR-pegged ERC-20 token (INRToken) and real-time ETH-INR conversion.
B.E. Information Technology | Savitribai Phule Pune University | 2024–25  
Team: Aansh Mattoo · Himanshu Pandita · Himanshu Kandpal · Neha Sonkusare  
Guide: Prof. Ujwala Salunke · D.Y. Patil Institute of Technology, Pimpri
---
🚀 The Problem We Solved
Blockchain marketplaces are brilliant in theory — but Ethereum's price swings wildly. A product priced at ₹1,200 today might cost the buyer ₹900 or ₹1,500 worth of ETH tomorrow. Sellers hate this. Buyers hate this. Everyone avoids crypto commerce because of it.
Existing stablecoins are USD-pegged and irrelevant to Indian users.
Our fix: A custom INR-pegged token that locks transaction value in rupees, while the actual crypto transfer happens under the hood in real time.
---
✨ Key Features
Feature	Description
💰 INRToken (ERC-20)	Custom token pegged 1:1 to INR value
📈 Live ETH-INR Conversion	CoinGecko API fetches real-time rates at purchase moment
🔥 Mint & Burn Mechanism	Tokens minted on deposit, burned on withdrawal
🛒 Dual Payment Methods	Buy with ETH or buy with INRToken
🔐 Smart Contract Logic	All core ops on Ethereum testnet — transparent & tamper-proof
🦊 MetaMask Integration	Seamless Web3 wallet connect via Ethers.js
📦 Product Marketplace	List, explore, and purchase products on-chain
---
🧱 Tech Stack
Blockchain
Solidity (Smart Contracts)
Ethereum Testnet (Goerli / Hardhat local)
Ethers.js (Smart Contract Connector)
Backend
Node.js + Express
MongoDB (product & user data)
JWT Authentication
CoinGecko API (live ETH-INR price)
Frontend
React.js (Vite)
MetaMask / Web3Modal (wallet integration)
Dev Tools
Remix IDE
Hardhat
Slither / MythX (security analysis)
---
🏗️ System Architecture
```
UI (React.js)
    │
    ├── Marketplace (List / Buy with ETH or Token)
    └── Profile (Wallet Balance, Deposit, Withdraw)
         │
         └── REST API (JWT Authenticated)
              │
              ├── Product Controller  ──────► MongoDB
              ├── Wallet Module       ──────► INRToken Contract
              └── Blockchain Module   ──────► External API (CoinGecko)
                       │
                       └── Smart Contract (Solidity)
                                │
                                └── Ethereum Blockchain
                                    - Mint/Burn Tokens
                                    - Transfer ETH
                                    - Transfer Product Ownership
```
---
⚙️ How It Works
Buying with ETH
User selects a product priced in INR (e.g., ₹1,200)
Backend fetches live ETH-INR rate from CoinGecko
Calculates exact ETH equivalent: `₹1200 / ETH_INR_rate`
Smart contract transfers ETH from buyer → seller
Product ownership transferred on-chain
MongoDB updated with new owner
Buying with INRToken
User deposits ETH → smart contract mints equivalent INRTokens
User buys product → INRTokens deducted from buyer, credited to seller
Seller withdraws → tokens burned, ETH released
---
📊 Test Results
Test Case	Description	Result
TC01	Token mint on INR deposit	✅ Pass
TC02	Token burn on INR withdrawal	✅ Pass
TC03	ETH conversion for purchase	✅ Pass
TC04	Prevent buying own product	✅ Pass
TC05	Unauthorized token mint blocked	✅ Pass
TC06	Live price fetch accuracy	✅ Pass
TC07	Insufficient balance rejection	✅ Pass
TC08	Product listing validation	✅ Pass
TC09	Token transfer between users	✅ Pass
Transaction Accuracy (from terminal logs):
5-minute latency: 99.98%
10-minute latency: 99.95%
15-minute latency: 99.07%
30-minute latency: 99.73%
---
📸 Screenshots
Main Page	Product Listing	Profile & Wallet
Welcome screen with Explore/List CTA	List product with name, type, price in INR	User info, listed & purchased products

Purchase Flow	Token Transfer	Deployment
Choose: Buy with ETH or Token	On-chain ETH + ownership transfer	Hardhat deploy to local blockchain
---
🔮 Future Scope
AI-based ETH forecasting — predict optimal sell timing for received ETH
CBDC integration — connect with RBI's Digital Rupee
Somnia Blockchain migration — near-instant transactions, minimal gas fees
Mobile app — React Native frontend with WalletConnect
---
📄 Research Paper
Title: A Blockchain-Based Marketplace with Stable Transaction Mechanism Using INR-Equivalent Tokenization  
Conference: 2nd International Conference on Information Technology and Intelligence (ITI2025)  
Paper ID: 74 | Status: Under Review
---
🏃 Getting Started
```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/blockchain-inr-marketplace.git
cd blockchain-inr-marketplace

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Add: RPC_URL, PRIVATE_KEY, INR_TOKEN_ADDRESS, MARKET_CONTRACT_ADDRESS, INFURA_PROJECT_ID

# Start local blockchain
npx hardhat node

# Deploy contracts
npx hardhat run scripts/deploy.js --network localhost

# Start backend
cd backend && node server.js

# Start frontend
cd frontend && npm run dev
```
---
📋 Requirements
Node.js 18+
MetaMask browser extension
MongoDB (local or Atlas)
Infura / Alchemy project ID
---
Built with ❤️ at D.Y. Patil Institute of Technology, Pimpri, Pune
