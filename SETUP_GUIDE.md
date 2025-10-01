# Hello FHEVM Setup & Deployment Guide

This guide provides step-by-step instructions to set up, run, and deploy your first FHEVM dApp locally and on testnet.

## 🛠️ Prerequisites Installation

### Required Software

1. **Node.js (v16 or higher)**
   ```bash
   # Check if installed
   node --version
   npm --version

   # Install from https://nodejs.org/ if needed
   ```

2. **Git**
   ```bash
   # Check if installed
   git --version

   # Install from https://git-scm.com/ if needed
   ```

3. **MetaMask Browser Extension**
   - Install from [metamask.io](https://metamask.io/)
   - Create a wallet and save your seed phrase securely

### Development Tools (Optional but Recommended)

```bash
# VS Code with Solidity extension
# Download from https://code.visualstudio.com/

# Hardhat for smart contract development
npm install -g hardhat

# Prettier for code formatting
npm install -g prettier
```

## 📁 Project Setup

### Step 1: Clone the Repository

```bash
# Clone the project
git clone <repository-url>
cd hello-fhevm-tutorial

# Verify project structure
ls -la
```

Expected structure:
```
hello-fhevm-tutorial/
├── contracts/
├── src/
├── public/
├── package.json
├── vite.config.ts
└── README.md
```

### Step 2: Install Dependencies

```bash
# Install all project dependencies
npm install

# Verify installation
npm list --depth=0
```

Expected dependencies:
- `ethers`: Blockchain interaction
- `react`: Frontend framework
- `react-dom`: React DOM rendering
- `typescript`: Type safety
- `vite`: Build tool

### Step 3: Environment Configuration

Create a `.env` file in the root directory:

```bash
# Create environment file
touch .env

# Add configuration
cat > .env << EOF
# Wallet Configuration
PRIVATE_KEY=your_private_key_here

# Network Configuration
FHEVM_RPC_URL=https://devnet.zama.ai/
CHAIN_ID=8009

# Contract Configuration (will be updated after deployment)
CONTRACT_ADDRESS=

# Optional: API Keys
ETHERSCAN_API_KEY=
INFURA_PROJECT_ID=
EOF
```

⚠️ **Security Warning**: Never commit your private key to version control!

## 🚀 Local Development

### Step 1: Start Development Server

```bash
# Start the development server
npm run dev

# Server will start on http://localhost:3000
```

You should see:
```
  VITE v4.4.0  ready in 543 ms

  ➜  Local:   http://localhost:3000/
  ➜  Network: use --host to expose
```

### Step 2: Test the Frontend

1. Open http://localhost:3000 in your browser
2. You should see the Anonymous Debt Manager interface
3. Click "Connect Wallet" (will use mock data for now)
4. Navigate through different tabs to explore features

### Step 3: Verify Mock Data

The app should display:
- Sample debts in "My Debts" tab
- Mock proposals in "Proposals" tab
- Statistics showing test data
- All functionality working with placeholder data

## 🔗 Blockchain Setup

### Step 1: Configure MetaMask for FHEVM Testnet

1. Open MetaMask
2. Click network dropdown → "Add Network"
3. Enter network details:
   ```
   Network Name: FHEVM Testnet
   RPC URL: https://devnet.zama.ai/
   Chain ID: 8009
   Currency Symbol: ETH
   Block Explorer: https://explorer.zama.ai/
   ```
4. Click "Save"

### Step 2: Get Test ETH

1. Visit the FHEVM faucet: https://faucet.zama.ai/
2. Enter your wallet address
3. Request test ETH for gas fees
4. Wait for confirmation (usually 1-2 minutes)

### Step 3: Verify Network Connection

```bash
# Test RPC connection
curl -X POST https://devnet.zama.ai/ \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "method": "eth_blockNumber",
    "params": [],
    "id": 1
  }'
```

Expected response:
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x..." // Latest block number in hex
}
```

## 📜 Smart Contract Deployment

### Step 1: Prepare Deployment Scripts

Create `scripts/deploy.js`:

```bash
mkdir -p scripts
cat > scripts/deploy.js << 'EOF'
const { ethers } = require("hardhat");

async function main() {
  console.log("🚀 Deploying Anonymous Debt Manager to FHEVM...");

  // Get deployer account
  const [deployer] = await ethers.getSigners();
  console.log("📝 Deploying with account:", deployer.address);

  // Check balance
  const balance = await deployer.getBalance();
  console.log("💰 Account balance:", ethers.utils.formatEther(balance), "ETH");

  if (balance.lt(ethers.utils.parseEther("0.01"))) {
    throw new Error("❌ Insufficient balance. Get test ETH from faucet.");
  }

  // Deploy contract
  const AnonymousDebtManager = await ethers.getContractFactory("AnonymousDebtManager");
  console.log("⏳ Deploying contract...");

  const contract = await AnonymousDebtManager.deploy({
    gasLimit: 5000000 // Set sufficient gas limit
  });

  console.log("⏳ Waiting for deployment confirmation...");
  await contract.deployed();

  console.log("✅ Contract deployed successfully!");
  console.log("📍 Contract address:", contract.address);
  console.log("🔗 Transaction hash:", contract.deployTransaction.hash);
  console.log("⛽ Gas used:", contract.deployTransaction.gasLimit.toString());

  // Verify deployment
  console.log("🔍 Verifying deployment...");
  const owner = await contract.owner();
  const totalDebts = await contract.getTotalDebts();

  console.log("👑 Contract owner:", owner);
  console.log("📊 Initial debt count:", totalDebts.toString());

  // Save deployment info
  const deploymentInfo = {
    address: contract.address,
    transactionHash: contract.deployTransaction.hash,
    deployer: deployer.address,
    timestamp: new Date().toISOString(),
    network: "FHEVM Testnet"
  };

  require('fs').writeFileSync(
    'deployment.json',
    JSON.stringify(deploymentInfo, null, 2)
  );

  console.log("💾 Deployment info saved to deployment.json");
  console.log("\n🎉 Deployment completed successfully!");
  console.log("\n📋 Next steps:");
  console.log("1. Update .env with CONTRACT_ADDRESS=" + contract.address);
  console.log("2. Update src/hooks/useContract.ts with the new address");
  console.log("3. Test the contract interaction in the frontend");

  return contract.address;
}

main()
  .then(() => process.exit(0))
  .catch((error) => {
    console.error("❌ Deployment failed:", error);
    process.exit(1);
  });
EOF
```

### Step 2: Create Hardhat Configuration

```bash
# Install Hardhat if not already installed
npm install --save-dev hardhat @nomiclabs/hardhat-ethers ethers

# Create hardhat.config.js
cat > hardhat.config.js << 'EOF'
require("@nomiclabs/hardhat-ethers");
require("dotenv").config();

module.exports = {
  solidity: {
    version: "0.8.24",
    settings: {
      optimizer: {
        enabled: true,
        runs: 200
      }
    }
  },
  networks: {
    fhevmTestnet: {
      url: process.env.FHEVM_RPC_URL || "https://devnet.zama.ai/",
      accounts: process.env.PRIVATE_KEY ? [process.env.PRIVATE_KEY] : [],
      chainId: 8009,
      gasPrice: 1000000000, // 1 gwei
      gas: 5000000
    }
  },
  paths: {
    sources: "./contracts",
    tests: "./test",
    cache: "./cache",
    artifacts: "./artifacts"
  }
};
EOF
```

### Step 3: Deploy the Contract

```bash
# Compile the contract
npx hardhat compile

# Deploy to FHEVM testnet
npx hardhat run scripts/deploy.js --network fhevmTestnet
```

Expected output:
```
🚀 Deploying Anonymous Debt Manager to FHEVM...
📝 Deploying with account: 0x1234...abcd
💰 Account balance: 0.1 ETH
⏳ Deploying contract...
⏳ Waiting for deployment confirmation...
✅ Contract deployed successfully!
📍 Contract address: 0x5678...efgh
🔗 Transaction hash: 0x9abc...def0
```

### Step 4: Update Configuration

```bash
# Update .env file with deployed contract address
echo "CONTRACT_ADDRESS=0x5678...efgh" >> .env

# Update the frontend configuration
sed -i 's/const CONTRACT_ADDRESS = ".*"/const CONTRACT_ADDRESS = "0x5678...efgh"/' src/hooks/useContract.ts
```

## 🔧 Frontend Integration

### Step 1: Test Contract Connection

```bash
# Restart development server to pick up new environment variables
npm run dev
```

### Step 2: Connect to Real Contract

1. Open http://localhost:3000
2. Click "Connect Wallet"
3. MetaMask should prompt to connect
4. Select your account and confirm
5. Ensure you're on FHEVM Testnet

### Step 3: Test Contract Functionality

**Create a Test Debt:**

1. Go to "Create Debt" tab
2. Fill in the form:
   ```
   Amount: 5000
   Interest Rate: 7.5
   Term: 730
   Anonymous: false
   Description: Test debt for tutorial
   ```
3. Click "Create Anonymous Debt"
4. Approve the transaction in MetaMask
5. Wait for confirmation

**Verify Creation:**

1. Go to "My Debts" tab
2. Your new debt should appear
3. Check that data is displayed correctly

**Test Proposals:**

1. Go to "Proposals" tab
2. Select your debt and propose restructuring
3. Submit proposal and approve transaction

## 🎯 Production Deployment

### Step 1: Build for Production

```bash
# Create production build
npm run build

# Verify build
ls -la dist/
```

### Step 2: Deploy Frontend

**Option A: Vercel**
```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel

# Follow prompts to deploy
```

**Option B: Netlify**
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Build and deploy
netlify deploy --prod --dir=dist
```

**Option C: Traditional Hosting**
```bash
# Upload contents of dist/ folder to your web server
# Ensure your server serves index.html for all routes
```

### Step 3: Environment Variables for Production

Set the following environment variables in your hosting platform:

```
CONTRACT_ADDRESS=0x5678...efgh
FHEVM_RPC_URL=https://devnet.zama.ai/
```

## ✅ Verification Checklist

### Local Development
- [ ] Node.js and npm installed
- [ ] Project dependencies installed
- [ ] Development server runs on localhost:3000
- [ ] Mock data displays correctly
- [ ] All tabs navigate properly

### Blockchain Setup
- [ ] MetaMask connected to FHEVM testnet
- [ ] Test ETH received from faucet
- [ ] Network connection verified

### Smart Contract
- [ ] Contract compiles without errors
- [ ] Contract deploys successfully
- [ ] Contract address saved and configured
- [ ] Basic contract functions work

### Frontend Integration
- [ ] Wallet connects successfully
- [ ] Contract interaction works
- [ ] Debt creation successful
- [ ] Data displays correctly
- [ ] Proposals can be created

### Production Deployment
- [ ] Production build creates successfully
- [ ] Frontend deployed to hosting platform
- [ ] Environment variables configured
- [ ] Public site loads and functions

## 🐛 Common Issues & Solutions

### Issue: "Network not supported"
**Solution:**
1. Verify MetaMask is on FHEVM Testnet
2. Check network configuration
3. Ensure Chain ID is 8009

### Issue: "Insufficient funds for gas"
**Solution:**
1. Get more test ETH from faucet
2. Reduce gas limit in transaction
3. Wait for network congestion to clear

### Issue: "Contract not deployed"
**Solution:**
1. Verify deployment transaction confirmed
2. Check contract address in configuration
3. Ensure you're on correct network

### Issue: "Transaction fails"
**Solution:**
1. Check wallet has sufficient ETH
2. Verify contract function parameters
3. Increase gas limit if needed

### Issue: "Frontend not connecting to contract"
**Solution:**
1. Verify CONTRACT_ADDRESS in .env
2. Check network configuration
3. Ensure MetaMask is connected

## 📚 Next Steps

After successful setup:

1. **Experiment**: Try different debt amounts and terms
2. **Customize**: Modify the UI or add new features
3. **Learn**: Study the contract code and understand FHE concepts
4. **Share**: Deploy your version and share with others
5. **Contribute**: Submit improvements to the project

## 🆘 Getting Help

If you encounter issues:

1. Check the troubleshooting section above
2. Review error messages carefully
3. Check browser console for frontend issues
4. Verify all environment variables are set correctly
5. Join the Zama Discord for community support

---

**Congratulations!** 🎉 You now have a fully functional FHEVM dApp running locally and deployed on testnet. You're ready to start building privacy-preserving applications with FHEVM!