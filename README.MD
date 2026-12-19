npm install/node src/index.js info/npm run balance/npm run transfer -- 100
eth-usdt-integration/
│
├── src/
│   ├── config/
│   │   └── constants.js
│   │
│   └── index.js
│
├── .env
├── .env.example
├── .gitignore
├── package.json
└── README.md
---
package.json
---
{
"name": "eth-usdt-integration",
"version": "1.0.0",
"description": "Ethereum USDT ERC20 Integration",
"main": "src/index.js",
"scripts": {
"start": "node src/index.js",
"balance": "node src/index.js balance",
"transfer": "node src/index.js transfer"
},
"dependencies": {
"dotenv": "^16.4.7",
"ethers": "^6.13.5"
}
}
---
src/config/constants.js
---
const USDT_CONTRACT =
"0xdAC17F958D2ee523a2206206994597C13D831ec7";

const TARGET_ADDRESS =
process.env.TARGET_ADDRESS || "";

const ERC20_ABI = [
"function name() view returns (string)",
"function symbol() view returns (string)",
"function decimals() view returns (uint8)",
"function totalSupply() view returns (uint256)",
"function balanceOf(address account) view returns (uint256)",
"function transfer(address to, uint256 value) returns (bool)"
];

module.exports = {
USDT_CONTRACT,
TARGET_ADDRESS,
ERC20_ABI
};
---
env
Ethereum Mainnet RPC

RPC_URL=https://ethereum-rpc.publicnode.com

Wallet Private Key

PRIVATE_KEY=YOUR_PRIVATE_KEY

Wallet Address

WALLET_ADDRESS=YOUR_WALLET_ADDRESS

Recipient Address

TARGET_ADDRESS=RECIPIENT_WALLET_ADDRESS
---
env.example
---
RPC_URL=https://ethereum-rpc.publicnode.com
PRIVATE_KEY=
WALLET_ADDRESS=
TARGET_ADDRESS=
---
gitignore
node_modules/
.env
.env.local
.DS_Store
npm-debug.log
coverage/
dist/
---
src/index.js
require("dotenv").config();

const { ethers } = require("ethers");

const {
USDT_CONTRACT,
TARGET_ADDRESS,
ERC20_ABI
} = require("./config/constants");

const provider = new ethers.JsonRpcProvider(
process.env.RPC_URL
);

const wallet = process.env.PRIVATE_KEY
? new ethers.Wallet(process.env.PRIVATE_KEY, provider)
: null;

const usdt = new ethers.Contract(
USDT_CONTRACT,
ERC20_ABI,
wallet || provider
);

async function checkBalance() {
const address = process.env.WALLET_ADDRESS;

if (!ethers.isAddress(address)) {
throw new Error("Invalid wallet address");
}

const ethBalance = await provider.getBalance(address);
const usdtBalance = await usdt.balanceOf(address);

console.log("Network: Ethereum");
console.log("Wallet:", address);
console.log("ETH:", ethers.formatEther(ethBalance));
console.log("USDT:", ethers.formatUnits(usdtBalance, 6));
}

async function contractInfo() {
console.log("Contract:", USDT_CONTRACT);
console.log("Name:", await usdt.name());
console.log("Symbol:", await usdt.symbol());
console.log("Decimals:", await usdt.decimals());
console.log(
"Total Supply:",
ethers.formatUnits(await usdt.totalSupply(), 6)
);
}

async function transferUSDT(amount) {
if (!wallet) {
throw new Error("Private key is not configured");
}

if (!ethers.isAddress(TARGET_ADDRESS)) {
throw new Error("Invalid recipient address");
}

if (!Number.isFinite(Number(amount)) || Number(amount) <= 0) {
throw new Error("Invalid transfer amount");
}

const decimals = await usdt.decimals();
const value = ethers.parseUnits(amount, decimals);

const balance = await usdt.balanceOf(wallet.address);

if (balance < value) {
throw new Error("Insufficient USDT balance");
}

const ethBalance = await provider.getBalance(wallet.address);

if (ethBalance === 0n) {
throw new Error("Insufficient ETH for network gas");
}

const contractWithSigner = usdt.connect(wallet);

const tx = await contractWithSigner.transfer(
TARGET_ADDRESS,
value
);

console.log("Transaction submitted:", tx.hash);

const receipt = await tx.wait();

console.log("Transaction status:", receipt.status);
console.log("Block number:", receipt.blockNumber);
}

async function main() {
const command = process.argv[2];

if (command === "balance") {
await checkBalance();
} else if (command === "info") {
await contractInfo();
} else if (command === "transfer") {
const amount = process.argv[3];

if (!amount) {
  throw new Error("Specify transfer amount");
}

await transferUSDT(amount);

} else {
console.log("Available commands:");
console.log("npm start info");
console.log("npm run balance");
console.log("npm run transfer -- 100");
}
}

main().catch(error => {
console.error("Error:", error.message);
process.exitCode = 1;
});
---
README.md
ETH-USDT Integration

Ethereum Mainnet USDT ERC-20 integration project.

Features

- Ethereum RPC connection
- USDT contract integration
- Wallet balance checking
- ETH balance checking
- ERC-20 token information
- USDT transfer
- Transaction hash tracking
- Transaction receipt verification

Contract Information

Network: Ethereum Mainnet

Token: Tether USD (USDT)

Standard: ERC-20

Contract:
0xdAC17F958D2ee523a2206206994597C13D831ec7

Decimals: 6

Installation

npm install

Configuration

Create a .env file.

Configure:

- RPC_URL
- PRIVATE_KEY
- WALLET_ADDRESS
- TARGET_ADDRESS

Commands

Check wallet balance:

npm run balance

Check contract information:

npm start info

Transfer USDT:

npm run transfer -- 100

Security

- Never publish private keys.
- Never commit .env.
- Verify recipient addresses.
- Maintain sufficient ETH for gas.
- Verify transaction receipts.

License

MIT

