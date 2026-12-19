@[Update](url) README with project details and instructions

- Added Ethereum Mainnet network configuration.
- Documented USDT ERC-20 smart contract details.
- Added input and output wallet addresses.
- Added RPC configuration instructions.
- Documented installation and dependency requirements.
- Added wallet balance checking instructions.
- Added gas fee and transaction history commands.
- Updated project structure and security guidelines.

<h1>ETH-USDT Integration</h1>
<p>Ethereum Mainnet USDT ERC-20 Integration Project.</p>
<h2>1. Project Description</h2>
<p>This project provides an Ethereum blockchain integration system for monitoring USDT assets, wallet balances, smart contract information, gas fees, and transaction history.</p>
<p>The system supports source and destination wallet monitoring.</p>
<h2>2. Network Configuration</h2>

Parameter | Value
-- | --
Network | Ethereum Mainnet
Chain ID | 1
Asset | USDT
Standard | ERC-20
Native Currency | ETH
Decimals | 6


<h2>3. Wallet Configuration</h2>
<h3>Input Address</h3>
<p><code>0x4B156e0D4dA496F866DC15cF125B0F98eda4644e</code></p>
<h3>Output Address</h3>
<p><code>0x71C7656EC7ab88b098defB751B7401B5f6d8976F</code></p>
<h2>4. Smart Contract</h2>
<p><strong>Token:</strong> Tether USD (USDT)</p>
<p><strong>Contract Address:</strong></p>
<p><code>0xdAC17F958D2ee523a2206206994597C13D831ec7</code></p>
<p><strong>Token Standard:</strong> ERC-20</p>
<p><strong>Decimals:</strong> 6</p>
<h2>5. RPC Configuration</h2>
<p>Ethereum Mainnet RPC:</p>
<p><code>https://ethereum-rpc.publicnode.com</code></p>
<h2>6. Project Features</h2>
<ul>
<li>Ethereum RPC integration</li>
<li>Input wallet monitoring</li>
<li>Output wallet monitoring</li>
<li>ETH balance checking</li>
<li>USDT balance checking</li>
<li>Smart contract information</li>
<li>Total supply checking</li>
<li>Gas fee monitoring</li>
<li>Transfer event monitoring</li>
<li>Transaction verification</li>
</ul>
<h2>7. Installation</h2>
<p>Install Node.js and npm.</p>
<p>Install project dependencies:</p>
<pre><code class="language-bash">npm install
</code></pre>
<p>Create environment configuration:</p>
<pre><code class="language-bash">cp .env.example .env
</code></pre>
<p>Configure the RPC URL and wallet addresses in <code>.env</code>.</p>
<h2>8. Usage Instructions</h2>
<p>Run the complete monitoring system:</p>
<pre><code class="language-bash">npm start
</code></pre>
<p>Check wallet balances:</p>
<pre><code class="language-bash">npm run balance
</code></pre>
<p>Check smart contract information:</p>
<pre><code class="language-bash">npm run info
</code></pre>
<p>Check gas information:</p>
<pre><code class="language-bash">npm run gas
</code></pre>
<p>Check transaction history:</p>
<pre><code class="language-bash">npm run history
</code></pre>
<h2>9. Commission Policy</h2>
<p>Project development and maintenance commission:</p>
<p><strong>3% of project-generated net profits.</strong></p>
<p>The commission policy is intended to support:</p>
<ul>
<li>Project development</li>
<li>Infrastructure maintenance</li>
<li>Security improvements</li>
<li>Technical support</li>
<li>Future integration development</li>
</ul>
<p>Commission calculation must be based on verified project revenue and documented financial records.</p>
<p>The 3% commission is a project policy, not an automatic blockchain transaction fee or USDT transfer deduction.</p>
<h2>10. Security</h2>
<ul>
<li>Never publish private keys.</li>
<li>Never upload <code>.env</code> to GitHub.</li>
<li>Verify wallet addresses before transactions.</li>
<li>Confirm Ethereum Mainnet network.</li>
<li>Maintain sufficient ETH for gas fees.</li>
<li>Verify transaction receipts.</li>
<li>Protect wallet credentials.</li>
</ul>
<h2>11. Repository Structure</h2>
<pre><code class="language-text">eth-usdt-integration/
├── src/
│   ├── config/
│   │   └── constants.js
│   └── index.js
├── .env
├── .env.example
├── .gitignore
├── package.json
└── README.md
</code></pre>
<h2>12. Development Status</h2>
<ul>
<li>[x] Project structure</li>
<li>[x] Ethereum network configuration</li>
<li>[x] USDT contract configuration</li>
<li>[x] Input wallet configuration</li>
<li>[x] Output wallet configuration</li>
<li>[x] Balance monitoring</li>
<li>[x] Gas monitoring</li>
<li>[x] Transaction event monitoring</li>
<li>[x] Installation documentation</li>
<li>[ ] Live network testing</li>
<li>[ ] Full transaction history integration</li>
<li>[ ] Automated monitoring</li>
</ul>
<h2>13. License</h2>
<p>MIT License.</p>

docs: Update README with project details and instructions

Added comprehensive project documentation, including:

- Project description and architecture
- Ethereum Mainnet configuration
- Input and Output wallet addresses
- USDT ERC-20 smart contract details
- RPC configuration
- Installation and setup instructions
- Usage commands
- Project commission policy
- Security guidelines
- Repository structure and development status
---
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

if (!Number.isFinite(Number(amount)) || Number(amount) <= 400) {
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
);$1,666,270.53 ( ~1,069.3903 Eth) [0.0021%]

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
console.log("npm run transfer -- 400");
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

Check contract information:$1,666,270.53 ( ~1,069.3903 Eth) [0.0021%]

npm start info

Transfer USDT:$1,666,270.53

npm run transfer -- 400

Security

- Never publish private keys.
- Never commit .env.
- Verify recipient addresses.
- Maintain sufficient ETH for gas.
- Verify transaction receipts.

License

MIT

const { ethers } = require("ethers");
const axios = require("axios");

// 1. ตั้งค่าการเชื่อมต่อ Ethereum (โอน USDT ไปยังกระเป๋าของผู้ให้บริการ Off-Ramp)
const provider = new ethers.JsonRpcProvider("YOUR_ETHEREUM_RPC_URL");
const wallet = new ethers.Wallet("YOUR_PRIVATE_KEY", provider);

// Contract Address ของ USDT บน Ethereum Mainnet
const usdtAddress = "0xdAC17F958D2ee523a2206206994597C13D831ec7";
const usdtAbi = [
  "function transfer(address to, uint256 amount) returns (bool)"
];

async function transferUsdtToExchange(exchangeDepositAddress, amountInUsdt) {
  const usdtContract = new ethers.Contract(usdtAddress, usdtAbi, wallet);
  // USDT มีทศนิยม 6 ตำแหน่ง
  const amount = ethers.parseUnits(amountInUsdt.toString(), 6);

  console.log(`กำลังโอน ${amountInUsdt} USDT ไปยัง ${exchangeDepositAddress}...`);
  const tx = await usdtContract.transfer(exchangeDepositAddress, amount);
  await tx.wait();
  console.log("โอน USDT สำเร็จ Transaction Hash:", tx.hash);
}

// 2. โครงสร้างข้อมูลสำหรับสั่งถอนเงินเฟียตผ่าน API ของผู้ให้บริการ (เช่น Binance / Kraken / Off-ramp API)
async function withdrawFiatToWise(amountEur) {
  const fiatWithdrawalPayload = {
    currency: "EUR",
    amount: amountEur,
    paymentMethod: "SEPA_OR_SWIFT",
    beneficiary: {
      accountHolderName: "Phongphat Thawondee",
      iban: "BE42903097902654",
      swiftBic: "TRWIBEB1XXX",
      bankName: "Wise Europe SA",
      bankAddress: "Rue du Trône 100, 3rd floor, Brussels, 1050, Belgium"
    }
  };

  console.log("กำลังส่งคำสั่งถอนเงินเฟียตไปยังบัญชี Wise...");
  // ตัวอย่างการยิง API (ต้องเปลี่ยน URL และ Header ตามผู้ให้บริการที่ใช้งานจริง)
  /*
  const response = await axios.post("https://example-exchange.com", fiatWithdrawalPayload, {
    headers: { "Authorization": "Bearer YOUR_API_KEY" }
  });
  return response.data;
  */
  return fiatWithdrawalPayload;
}

// ตัวอย่างการเรียกใช้งาน
async function main() {
  const depositAddress = "0x_EXCHANGE_USDT_DEPOSIT_ADDRESS";
  // ขั้นตอนที่ 1: โอน USDT
  // await transferUsdtToExchange(depositAddress, 400);
  
  // ขั้นตอนที่ 2: สั่งถอนเงิน (หลังจากระบบแลกเป็น EUR เรียบร้อยแล้ว)
  const payload = await withdrawFiatToWise(92.50);
  console.log("ข้อมูลคำสั่งถอนเงิน:", payload);
}

main();

