# Cryptocurrency Integration Guide - Escrow App

## 📋 Overview

This guide covers integrating cryptocurrency payments (USDT/USDC stablecoins) into the Escrow app using Web3, WalletConnect, and smart contracts.

**Supported Cryptocurrencies:**
- USDT (Tether) on Ethereum & Polygon
- USDC (USD Coin) on Ethereum & Polygon

**Estimated Time:** 60-90 minutes

---

## 🎯 What You'll Set Up

1. Web3 Infrastructure (Infura/Alchemy)
2. Smart Contract for Escrow (Optional)
3. WalletConnect Integration
4. USDT/USDC Token Integration
5. Wallet Connection in Flutter
6. Transaction Monitoring

---

## Step 1: Choose Network

### Mainnet vs Testnet

| Network | Cost per Transaction | Speed | Use Case |
|---------|---------------------|-------|----------|
| Ethereum Mainnet | $5-50 | 15s | Production (expensive!) |
| Ethereum Sepolia (Testnet) | Free | 15s | Development |
| Polygon Mainnet | $0.01-0.10 | 2s | **Recommended for Production** |
| Polygon Mumbai (Testnet) | Free | 2s | Development |

**Recommendation:** Use **Polygon** for lower fees and faster transactions.

---

## Step 2: Set Up Web3 Provider

### Option A: Infura (Recommended)

1. **Sign Up:**
   - Visit: https://infura.io/
   - Create free account

2. **Create Project:**
   - Click "Create New Project"
   - Name: `Escrow App`
   - Network: Ethereum & Polygon

3. **Get API Keys:**
   ```
   Ethereum Mainnet: https://mainnet.infura.io/v3/YOUR_PROJECT_ID
   Ethereum Sepolia: https://sepolia.infura.io/v3/YOUR_PROJECT_ID
   Polygon Mainnet: https://polygon-mainnet.infura.io/v3/YOUR_PROJECT_ID
   Polygon Mumbai: https://polygon-mumbai.infura.io/v3/YOUR_PROJECT_ID
   ```

4. **Security Settings:**
   - Enable "Contract Addresses" allowlist
   - Enable "API Key Secret"

### Option B: Alchemy

1. Visit: https://www.alchemy.com/
2. Create app
3. Get API key

### Store Keys Securely

```dart
// lib/core/constants/web3_config.dart
class Web3Config {
  // Development (Testnet)
  static const String polygonMumbaiRpcUrl =
      'https://polygon-mumbai.infura.io/v3/YOUR_PROJECT_ID';

  // Production (Mainnet)
  static const String polygonMainnetRpcUrl =
      'https://polygon-mainnet.infura.io/v3/YOUR_PROJECT_ID';

  // Token Contract Addresses
  static const String usdtPolygonAddress =
      '0xc2132D05D31c914a87C6611C10748AEb04B58e8F'; // USDT on Polygon

  static const String usdcPolygonAddress =
      '0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174'; // USDC on Polygon

  // Escrow Contract (deploy your own)
  static const String escrowContractAddress =
      '0x...'; // Your deployed contract
}
```

---

## Step 3: Understand Token Contracts

### ERC-20 Standard

USDT and USDC are ERC-20 tokens with standard interface:

```solidity
interface IERC20 {
    function balanceOf(address account) external view returns (uint256);
    function transfer(address to, uint256 amount) external returns (bool);
    function approve(address spender, uint256 amount) external returns (bool);
    function transferFrom(address from, address to, uint256 amount) external returns (bool);
}
```

### Token Decimals

- **USDT/USDC on Ethereum:** 6 decimals
- **USDC on Polygon:** 6 decimals
- **1 USDT** = 1,000,000 (in contract)

```dart
// Convert display amount to contract amount
double userAmount = 100.50; // $100.50
int contractAmount = (userAmount * 1000000).toInt(); // 100500000

// Convert contract amount to display
int contractAmount = 100500000;
double displayAmount = contractAmount / 1000000; // 100.50
```

---

## Step 4: Escrow Smart Contract (Optional)

### Option A: Use Platform Wallet (Simpler)

1. Generate unique wallet address for each escrow
2. Buyer sends USDT/USDC to escrow wallet
3. Platform controls private key
4. Release to seller after delivery

**Pros:** Simple, no smart contract deployment
**Cons:** Centralized, requires trust

### Option B: Smart Contract Escrow (Recommended)

1. Deploy escrow smart contract
2. Trustless, transparent
3. Code is law - automated release

**Example Smart Contract:**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";

contract EscrowContract is ReentrancyGuard {
    enum EscrowStatus { Created, Funded, Completed, Disputed, Cancelled }

    struct Escrow {
        address buyer;
        address seller;
        address token; // USDT or USDC contract address
        uint256 amount;
        EscrowStatus status;
        uint256 createdAt;
        uint256 deliveryDeadline;
    }

    mapping(uint256 => Escrow) public escrows;
    uint256 public escrowCounter;

    address public platformAddress;
    uint256 public platformFeePercent = 5; // 5% platform fee

    event EscrowCreated(uint256 indexed escrowId, address buyer, address seller, uint256 amount);
    event EscrowFunded(uint256 indexed escrowId);
    event EscrowCompleted(uint256 indexed escrowId);
    event EscrowDisputed(uint256 indexed escrowId);

    constructor(address _platformAddress) {
        platformAddress = _platformAddress;
    }

    function createEscrow(
        address _seller,
        address _token,
        uint256 _amount,
        uint256 _deliveryDeadline
    ) external returns (uint256) {
        require(_seller != address(0), "Invalid seller address");
        require(_amount > 0, "Amount must be greater than 0");

        escrowCounter++;

        escrows[escrowCounter] = Escrow({
            buyer: msg.sender,
            seller: _seller,
            token: _token,
            amount: _amount,
            status: EscrowStatus.Created,
            createdAt: block.timestamp,
            deliveryDeadline: _deliveryDeadline
        });

        emit EscrowCreated(escrowCounter, msg.sender, _seller, _amount);
        return escrowCounter;
    }

    function fundEscrow(uint256 _escrowId) external nonReentrant {
        Escrow storage escrow = escrows[_escrowId];
        require(msg.sender == escrow.buyer, "Only buyer can fund");
        require(escrow.status == EscrowStatus.Created, "Invalid status");

        IERC20 token = IERC20(escrow.token);
        require(
            token.transferFrom(msg.sender, address(this), escrow.amount),
            "Transfer failed"
        );

        escrow.status = EscrowStatus.Funded;
        emit EscrowFunded(_escrowId);
    }

    function releaseToSeller(uint256 _escrowId) external nonReentrant {
        Escrow storage escrow = escrows[_escrowId];
        require(msg.sender == escrow.buyer, "Only buyer can release");
        require(escrow.status == EscrowStatus.Funded, "Invalid status");

        // Calculate platform fee
        uint256 platformFee = (escrow.amount * platformFeePercent) / 100;
        uint256 sellerAmount = escrow.amount - platformFee;

        IERC20 token = IERC20(escrow.token);

        // Transfer to seller
        require(token.transfer(escrow.seller, sellerAmount), "Seller transfer failed");

        // Transfer fee to platform
        require(token.transfer(platformAddress, platformFee), "Fee transfer failed");

        escrow.status = EscrowStatus.Completed;
        emit EscrowCompleted(_escrowId);
    }

    function raiseDispute(uint256 _escrowId) external {
        Escrow storage escrow = escrows[_escrowId];
        require(
            msg.sender == escrow.buyer || msg.sender == escrow.seller,
            "Not authorized"
        );
        require(escrow.status == EscrowStatus.Funded, "Invalid status");

        escrow.status = EscrowStatus.Disputed;
        emit EscrowDisputed(_escrowId);
    }

    function resolveDispute(
        uint256 _escrowId,
        address _recipient,
        uint256 _amount
    ) external {
        require(msg.sender == platformAddress, "Only platform can resolve");
        Escrow storage escrow = escrows[_escrowId];
        require(escrow.status == EscrowStatus.Disputed, "Not disputed");

        IERC20 token = IERC20(escrow.token);
        require(token.transfer(_recipient, _amount), "Transfer failed");

        escrow.status = EscrowStatus.Completed;
    }
}
```

### Deploy Smart Contract

1. **Using Remix IDE:**
   - Visit: https://remix.ethereum.org/
   - Create new file: `EscrowContract.sol`
   - Paste contract code
   - Compile
   - Deploy to Mumbai testnet

2. **Using Hardhat:**
   ```bash
   npm install --save-dev hardhat
   npx hardhat init
   # Deploy script
   npx hardhat run scripts/deploy.js --network mumbai
   ```

3. **Get Contract Address:**
   - Copy deployed address
   - Add to `web3_config.dart`

---

## Step 5: Integrate WalletConnect

### 5.1 Add Dependencies

```yaml
# pubspec.yaml
dependencies:
  walletconnect_flutter_v2: ^2.1.13
  web3dart: ^2.7.3
  http: ^1.2.0
```

### 5.2 Initialize WalletConnect

```dart
// lib/features/payment/services/wallet_connect_service.dart

import 'package:walletconnect_flutter_v2/walletconnect_flutter_v2.dart';

class WalletConnectService {
  static final WalletConnectService _instance = WalletConnectService._internal();
  factory WalletConnectService() => _instance;
  WalletConnectService._internal();

  Web3App? _web3App;
  String? _currentSession;

  Future<void> initialize() async {
    _web3App = await Web3App.createInstance(
      projectId: 'YOUR_WALLETCONNECT_PROJECT_ID', // Get from https://cloud.walletconnect.com/
      metadata: PairingMetadata(
        name: 'Escrow App',
        description: 'Secure escrow platform',
        url: 'https://yourapp.com',
        icons: ['https://yourapp.com/icon.png'],
      ),
    );
  }

  Future<String?> connect() async {
    if (_web3App == null) await initialize();

    try {
      final ConnectResponse response = await _web3App!.connect(
        requiredNamespaces: {
          'eip155': RequiredNamespace(
            chains: ['eip155:137'], // Polygon Mainnet
            methods: ['eth_sendTransaction', 'personal_sign'],
            events: ['chainChanged', 'accountsChanged'],
          ),
        },
      );

      final Uri? uri = response.uri;
      if (uri != null) {
        // Show QR code or deep link to wallet
        // User scans with MetaMask, Trust Wallet, etc.
      }

      // Wait for session approval
      final SessionData? session = await response.session.future;
      if (session != null) {
        _currentSession = session.topic;
        final address = session.namespaces['eip155']?.accounts.first.split(':').last;
        return address;
      }
    } catch (e) {
      print('WalletConnect error: $e');
    }

    return null;
  }

  Future<void> disconnect() async {
    if (_currentSession != null && _web3App != null) {
      await _web3App!.disconnectSession(
        topic: _currentSession!,
        reason: Errors.getSdkError(Errors.USER_DISCONNECTED),
      );
      _currentSession = null;
    }
  }
}
```

### 5.3 Connect Wallet Screen

```dart
// lib/features/payment/screens/crypto_wallet_screen.dart

import 'package:flutter/material.dart';
import 'package:qr_flutter/qr_flutter.dart';

class CryptoWalletScreen extends StatefulWidget {
  @override
  _CryptoWalletScreenState createState() => _CryptoWalletScreenState();
}

class _CryptoWalletScreenState extends State<CryptoWalletScreen> {
  String? _walletAddress;
  bool _isConnecting = false;

  Future<void> _connectWallet() async {
    setState(() => _isConnecting = true);

    final address = await WalletConnectService().connect();

    if (address != null) {
      setState(() {
        _walletAddress = address;
        _isConnecting = false;
      });

      // Save to Firestore
      await FirebaseFirestore.instance
          .collection('users')
          .doc(FirebaseAuth.instance.currentUser!.uid)
          .update({
        'walletAddresses.polygon': address,
      });
    } else {
      setState(() => _isConnecting = false);
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Failed to connect wallet')),
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Crypto Wallet')),
      body: Padding(
        padding: EdgeInsets.all(16),
        child: _walletAddress == null
            ? _buildConnectWallet()
            : _buildWalletInfo(),
      ),
    );
  }

  Widget _buildConnectWallet() {
    return Column(
      mainAxisAlignment: MainAxisAlignment.center,
      children: [
        Icon(Icons.account_balance_wallet, size: 100, color: Colors.blue),
        SizedBox(height: 24),
        Text(
          'Connect Your Wallet',
          style: Theme.of(context).textTheme.headlineSmall,
        ),
        SizedBox(height: 16),
        Text(
          'Connect MetaMask, Trust Wallet, or any WalletConnect compatible wallet',
          textAlign: TextAlign.center,
        ),
        SizedBox(height: 32),
        ElevatedButton(
          onPressed: _isConnecting ? null : _connectWallet,
          child: _isConnecting
              ? CircularProgressIndicator()
              : Text('Connect Wallet'),
        ),
      ],
    );
  }

  Widget _buildWalletInfo() {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.stretch,
      children: [
        Card(
          child: Padding(
            padding: EdgeInsets.all(16),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text('Connected Wallet', style: TextStyle(fontWeight: FontWeight.bold)),
                SizedBox(height: 8),
                Text(_walletAddress!),
                SizedBox(height: 16),
                ElevatedButton(
                  onPressed: () => _fetchBalance(),
                  child: Text('View Balances'),
                ),
              ],
            ),
          ),
        ),
      ],
    );
  }

  Future<void> _fetchBalance() async {
    // Implement balance fetching
  }
}
```

---

## Step 6: Implement Token Operations

### 6.1 Check Token Balance

```dart
// lib/features/payment/services/crypto_service.dart

import 'package:web3dart/web3dart.dart';
import 'package:http/http.dart';

class CryptoService {
  late Web3Client _client;

  CryptoService() {
    _client = Web3Client(Web3Config.polygonMainnetRpcUrl, Client());
  }

  Future<double> getUSDTBalance(String walletAddress) async {
    final contract = DeployedContract(
      ContractAbi.fromJson(usdtAbiJson, 'USDT'),
      EthereumAddress.fromHex(Web3Config.usdtPolygonAddress),
    );

    final balanceFunction = contract.function('balanceOf');
    final balance = await _client.call(
      contract: contract,
      function: balanceFunction,
      params: [EthereumAddress.fromHex(walletAddress)],
    );

    // Convert from contract units (6 decimals) to display
    final balanceInUnits = balance.first as BigInt;
    return balanceInUnits.toInt() / 1000000;
  }

  Future<double> getUSDCBalance(String walletAddress) async {
    // Similar to USDT
    final contract = DeployedContract(
      ContractAbi.fromJson(usdcAbiJson, 'USDC'),
      EthereumAddress.fromHex(Web3Config.usdcPolygonAddress),
    );

    final balanceFunction = contract.function('balanceOf');
    final balance = await _client.call(
      contract: contract,
      function: balanceFunction,
      params: [EthereumAddress.fromHex(walletAddress)],
    );

    final balanceInUnits = balance.first as BigInt;
    return balanceInUnits.toInt() / 1000000;
  }
}

// ERC-20 ABI (simplified)
const String usdtAbiJson = '''
[
  {
    "constant": true,
    "inputs": [{"name": "account", "type": "address"}],
    "name": "balanceOf",
    "outputs": [{"name": "", "type": "uint256"}],
    "type": "function"
  },
  {
    "constant": false,
    "inputs": [
      {"name": "to", "type": "address"},
      {"name": "value", "type": "uint256"}
    ],
    "name": "transfer",
    "outputs": [{"name": "", "type": "bool"}],
    "type": "function"
  },
  {
    "constant": false,
    "inputs": [
      {"name": "spender", "type": "address"},
      {"name": "value", "type": "uint256"}
    ],
    "name": "approve",
    "outputs": [{"name": "", "type": "bool"}],
    "type": "function"
  }
]
''';

const String usdcAbiJson = usdtAbiJson; // Same ABI
```

### 6.2 Fund Escrow with Crypto

```dart
Future<String> fundEscrowWithCrypto({
  required String escrowId,
  required double amount,
  required String tokenType, // 'USDT' or 'USDC'
}) async {
  // 1. Get escrow contract address
  final escrowContract = DeployedContract(
    ContractAbi.fromJson(escrowContractAbiJson, 'EscrowContract'),
    EthereumAddress.fromHex(Web3Config.escrowContractAddress),
  );

  // 2. Approve token spend
  final tokenAddress = tokenType == 'USDT'
      ? Web3Config.usdtPolygonAddress
      : Web3Config.usdcPolygonAddress;

  final tokenContract = DeployedContract(
    ContractAbi.fromJson(usdtAbiJson, tokenType),
    EthereumAddress.fromHex(tokenAddress),
  );

  final approveFunction = tokenContract.function('approve');
  final amountInUnits = BigInt.from(amount * 1000000);

  // Approve escrow contract to spend tokens
  final approveTx = await _client.sendTransaction(
    credentials,
    Transaction.callContract(
      contract: tokenContract,
      function: approveFunction,
      parameters: [
        EthereumAddress.fromHex(Web3Config.escrowContractAddress),
        amountInUnits,
      ],
    ),
    chainId: 137, // Polygon
  );

  // Wait for approval transaction
  await _client.waitForTransaction(approveTx);

  // 3. Fund escrow
  final fundFunction = escrowContract.function('fundEscrow');
  final fundTx = await _client.sendTransaction(
    credentials,
    Transaction.callContract(
      contract: escrowContract,
      function: fundFunction,
      parameters: [BigInt.parse(escrowId)],
    ),
    chainId: 137,
  );

  return fundTx;
}
```

---

## Step 7: Monitor Transactions

### 7.1 Track Transaction Status

```dart
Future<TransactionReceipt?> waitForTransaction(String txHash) async {
  int attempts = 0;
  const maxAttempts = 60; // 60 attempts = ~2 minutes for Polygon

  while (attempts < maxAttempts) {
    try {
      final receipt = await _client.getTransactionReceipt(txHash);
      if (receipt != null) {
        return receipt;
      }
    } catch (e) {
      print('Waiting for transaction: $e');
    }

    await Future.delayed(Duration(seconds: 2));
    attempts++;
  }

  return null;
}
```

### 7.2 Display Transaction in UI

```dart
Widget buildTransactionStatus(String txHash) {
  return FutureBuilder<TransactionReceipt?>(
    future: waitForTransaction(txHash),
    builder: (context, snapshot) {
      if (snapshot.connectionState == ConnectionState.waiting) {
        return Column(
          children: [
            CircularProgressIndicator(),
            SizedBox(height: 16),
            Text('Transaction pending...'),
            TextButton(
              onPressed: () => _openBlockExplorer(txHash),
              child: Text('View on Explorer'),
            ),
          ],
        );
      }

      if (snapshot.hasData && snapshot.data!.status!) {
        return Column(
          children: [
            Icon(Icons.check_circle, color: Colors.green, size: 64),
            Text('Transaction Confirmed!'),
          ],
        );
      }

      return Column(
        children: [
          Icon(Icons.error, color: Colors.red, size: 64),
          Text('Transaction Failed'),
        ],
      );
    },
  );
}

void _openBlockExplorer(String txHash) async {
  final url = 'https://polygonscan.com/tx/$txHash';
  // Open in browser
}
```

---

## 🧪 Testing

### Test Networks & Faucets

1. **Get Test MATIC (for gas):**
   - Mumbai Faucet: https://faucet.polygon.technology/
   - Enter your wallet address
   - Receive test MATIC

2. **Get Test USDT/USDC:**
   - Mumbai doesn't have test USDT/USDC by default
   - Deploy your own test ERC-20 tokens
   - Or use Sepolia testnet which has test tokens

### Test Wallets
- **MetaMask:** Install browser extension
- **Trust Wallet:** Mobile app
- Add Mumbai network manually

---

## 🔒 Security Best Practices

1. **Never store private keys in code**
   ```dart
   // ❌ WRONG
   final privateKey = '0x1234...';

   // ✅ CORRECT
   // Keys managed by wallet (MetaMask, Trust Wallet)
   ```

2. **Validate addresses**
   ```dart
   bool isValidEthereumAddress(String address) {
     return RegExp(r'^0x[a-fA-F0-9]{40}$').hasMatch(address);
   }
   ```

3. **Handle gas estimation**
   ```dart
   final gasEstimate = await _client.estimateGas(
     to: contractAddress,
     data: encodedFunction,
   );
   final gasPrice = await _client.getGasPrice();
   final totalCost = gasEstimate * gasPrice.getInWei;
   ```

4. **Implement transaction limits**
   ```dart
   const MAX_TRANSACTION_AMOUNT = 10000; // $10,000
   if (amount > MAX_TRANSACTION_AMOUNT) {
     throw Exception('Amount exceeds limit');
   }
   ```

---

## ✅ Checklist

- [ ] Web3 provider set up (Infura/Alchemy)
- [ ] Smart contract deployed (or platform wallet ready)
- [ ] WalletConnect integrated
- [ ] Token balance checking working
- [ ] Test transaction successful on testnet
- [ ] Transaction monitoring implemented
- [ ] Error handling in place
- [ ] Security measures implemented

---

## 📚 Resources

- [Web3dart Documentation](https://pub.dev/packages/web3dart)
- [WalletConnect Docs](https://docs.walletconnect.com/)
- [Polygon Documentation](https://docs.polygon.technology/)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts/)
- [Ethereum Smart Contract Best Practices](https://consensys.github.io/smart-contract-best-practices/)

---

**Next:** Complete Flutter app implementation!
