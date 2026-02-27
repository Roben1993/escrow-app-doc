# Rwanda-Specific Setup Guide - Escrow App

## 🇷🇼 Optimized for Kigali, Rwanda & East African Market

### Updated Technology Stack

#### Payment Integration

**1. Cryptocurrency (Primary)** ✅
- USDT/USDC on Polygon network
- Low transaction fees ($0.01-0.10)
- Perfect for cross-border escrow
- No geographical restrictions

**2. Mobile Money (via Flutterwave)** 🆕
- MTN Mobile Money Rwanda
- Airtel Money Rwanda
- Bank transfers (BK, Equity, etc.)
- Visa/Mastercard cards

**3. Future: Stripe** (Optional)
- For international expansion
- Requires business entity in supported country

---

## 📍 Server Configuration for Rwanda

### Firebase Setup

**Optimal Region:** `europe-west1` (Belgium)
- Closest to Rwanda (~6,000 km)
- Best latency for East Africa (~130ms)
- Full feature support

```javascript
// Firebase Configuration
const firebaseConfig = {
  projectId: "escrow-app-rwanda",
  region: "europe-west1",
  firestoreLocation: "europe-west1",
  storageLocation: "europe-west1",
  functionsRegion: "europe-west1",
};
```

### Alternative Regions
- `europe-west3` (Frankfurt) - Similar latency
- `asia-south1` (Mumbai) - If focusing on Asian market
- ❌ Avoid `us-central1` - Higher latency to Rwanda

---

## 💳 Flutterwave Integration

### Why Flutterwave for Rwanda?

- ✅ Licensed in Rwanda
- ✅ Supports MTN Mobile Money
- ✅ Supports Airtel Money
- ✅ Local bank integration
- ✅ Multi-currency (RWF, USD, EUR)
- ✅ Lower fees than international processors

### Flutterwave Account Setup

1. **Sign Up:**
   - Visit: https://flutterwave.com/rw
   - Choose "Rwanda" as country
   - Business or Individual account

2. **Get API Keys:**
   - Public Key: `FLWPUBK-...`
   - Secret Key: `FLWSECK-...`
   - Encryption Key: `FLWSECK_TEST...`

3. **Test Mode:**
   - Start with Sandbox/Test keys
   - Test cards provided by Flutterwave

### Supported Payment Methods in Rwanda

| Method | Code | Typical Fee | Settlement Time |
|--------|------|-------------|-----------------|
| MTN Mobile Money | `mobile_money_rwanda` | 1.5% | Instant |
| Airtel Money | `mobile_money_rwanda` | 1.5% | Instant |
| Bank Transfer | `bank_transfer` | 1.4% | 1-2 days |
| Visa/Mastercard | `card` | 3.8% | 1-3 days |

---

## 📱 Mobile Money Integration

### Flutter Package

```yaml
# pubspec.yaml
dependencies:
  flutterwave_standard: ^1.0.8
```

### Mobile Money Payment Flow

```dart
// lib/features/payment/services/flutterwave_service.dart

import 'package:flutterwave_standard/flutterwave.dart';

class FlutterwaveService {
  final String publicKey = 'FLWPUBK-xxxxx';
  final String encryptionKey = 'FLWSECK_TESTxxxx';

  Future<String?> initializeMobileMoneyPayment({
    required double amount,
    required String currency,
    required String escrowId,
    required String phoneNumber,
    required String network, // 'MTN' or 'AIRTEL'
  }) async {
    final Customer customer = Customer(
      name: "Customer Name",
      phoneNumber: phoneNumber,
      email: "customer@email.com",
    );

    final Flutterwave flutterwave = Flutterwave(
      context: context,
      publicKey: publicKey,
      currency: currency, // RWF or USD
      redirectUrl: "https://yourapp.com/payment-callback",
      txRef: escrowId,
      amount: amount.toString(),
      customer: customer,
      paymentOptions: "mobilemoneyghana,mobilemoneyuganda,mobilemoneyrwanda",
      customization: Customization(
        title: "Escrow Payment",
        description: "Fund escrow transaction",
        logo: "https://yourapp.com/logo.png",
      ),
      isTestMode: true, // Set to false in production
    );

    final ChargeResponse response = await flutterwave.charge();

    if (response.success == true) {
      return response.transactionId;
    } else {
      throw Exception(response.message);
    }
  }
}
```

### Mobile Money Test Numbers

```
MTN Mobile Money Test:
Phone: +250788123456
PIN: 1234 (in sandbox)

Airtel Money Test:
Phone: +250738123456
PIN: 1234 (in sandbox)
```

---

## 🔧 Updated Dependencies

```yaml
# pubspec.yaml
dependencies:
  flutter:
    sdk: flutter

  # State Management
  provider: ^6.1.1

  # Navigation
  go_router: ^13.0.0

  # Firebase
  firebase_core: ^2.24.2
  firebase_auth: ^4.16.0
  cloud_firestore: ^4.14.0
  cloud_functions: ^4.6.0
  firebase_storage: ^11.6.0
  firebase_messaging: ^14.7.9

  # Payment - Crypto
  web3dart: ^2.7.3
  walletconnect_flutter_v2: ^2.1.13

  # Payment - Mobile Money (Flutterwave)
  flutterwave_standard: ^1.0.8  # 🆕 Added
  http: ^1.2.0

  # UI & Utils
  cached_network_image: ^3.3.0
  image_picker: ^1.0.7
  file_picker: ^6.1.1
  intl: ^0.18.1
  timeago: ^3.6.0
  country_code_picker: ^3.0.0  # For Rwanda +250

  # QR Code
  qr_flutter: ^4.1.0
  qr_code_scanner: ^1.0.1

  # Local Storage
  shared_preferences: ^2.2.2
  flutter_secure_storage: ^9.0.0

  # Validation
  email_validator: ^2.1.17

  # Loading & Animations
  shimmer: ^3.0.0
  lottie: ^2.7.0
```

---

## 💰 Currency Configuration

### Multi-Currency Support

```dart
// lib/core/constants/currency_config.dart

enum Currency {
  RWF, // Rwandan Franc
  USD, // US Dollar
  USDT, // Tether
  USDC, // USD Coin
}

class CurrencyConfig {
  static const Map<Currency, String> symbols = {
    Currency.RWF: 'FRw',
    Currency.USD: '\$',
    Currency.USDT: 'USDT',
    Currency.USDC: 'USDC',
  };

  static const Map<Currency, int> decimals = {
    Currency.RWF: 0, // No decimal places
    Currency.USD: 2,
    Currency.USDT: 6,
    Currency.USDC: 6,
  };

  // Approximate exchange rates (update from API)
  static const Map<Currency, double> toUSD = {
    Currency.RWF: 0.00077, // 1 RWF ≈ 0.00077 USD
    Currency.USD: 1.0,
    Currency.USDT: 1.0,
    Currency.USDC: 1.0,
  };

  static String format(double amount, Currency currency) {
    final decimals = CurrencyConfig.decimals[currency] ?? 2;
    final symbol = CurrencyConfig.symbols[currency] ?? '';

    if (currency == Currency.RWF) {
      return '$symbol ${amount.toStringAsFixed(0)}';
    }
    return '$symbol ${amount.toStringAsFixed(decimals)}';
  }
}
```

---

## 🌐 Connectivity Considerations

### Offline-First Strategy

Rwanda has good internet in Kigali, but offline support is still valuable:

```dart
// lib/core/utils/connectivity_service.dart

import 'package:connectivity_plus/connectivity_plus.dart';

class ConnectivityService {
  final Connectivity _connectivity = Connectivity();

  Stream<bool> get isOnline => _connectivity.onConnectivityChanged.map(
    (result) => result != ConnectivityResult.none,
  );

  Future<bool> checkConnection() async {
    final result = await _connectivity.checkConnectivity();
    return result != ConnectivityResult.none;
  }
}

// Enable Firestore offline persistence
FirebaseFirestore.instance.settings = Settings(
  persistenceEnabled: true,
  cacheSizeBytes: Settings.CACHE_SIZE_UNLIMITED,
);
```

---

## 📊 Updated Firestore Schema

```javascript
// Add Rwanda-specific fields

users/{userId}:
  - country: "Rwanda"
  - phoneNumber: "+250788123456" // E.164 format
  - preferredCurrency: "RWF" | "USD" | "USDT"
  - mobileMoneyProvider: "MTN" | "AIRTEL" | null
  - mobileMoneyNumber: "+250788123456"
  - kycStatus: "verified" | "pending" | "none"

escrows/{escrowId}:
  - currency: "RWF" | "USD" | "USDT" | "USDC"
  - paymentType: "mobile_money" | "crypto"
  - paymentProvider: "flutterwave" | "polygon"
  - amount: 50000 // In smallest unit (Francs)
  - amountUSD: 38.50 // Converted for reference

transactions/{transactionId}:
  - currency: "RWF"
  - paymentMethod: "mtn_mobile_money" | "airtel_money" | "crypto"
  - flutterwaveTransactionId: "FLW-xxx"
  - mobileMoneyNumber: "+250788123456"
```

---

## 🚀 Cloud Functions for Rwanda

```typescript
// firebase/functions/src/flutterwave-webhooks.ts

import * as functions from 'firebase-functions';
import * as admin from 'firebase-admin';

export const flutterwaveWebhook = functions
  .region('europe-west1') // 🎯 Rwanda-optimized
  .https.onRequest(async (req, res) => {
    const secretHash = functions.config().flutterwave.secret_hash;
    const signature = req.headers['verif-hash'];

    if (!signature || signature !== secretHash) {
      return res.status(401).send('Unauthorized');
    }

    const payload = req.body;

    if (payload.event === 'charge.completed') {
      const {
        tx_ref: escrowId,
        amount,
        currency,
        customer: { phone_number },
        flw_ref: transactionId,
      } = payload.data;

      // Update escrow status
      await admin.firestore()
        .collection('escrows')
        .doc(escrowId)
        .update({
          status: 'funded',
          'paymentDetails.flutterwaveTransactionId': transactionId,
          'paymentDetails.mobileMoneyNumber': phone_number,
          'paymentDetails.currency': currency,
          updatedAt: admin.firestore.FieldValue.serverTimestamp(),
        });

      // Send notification to seller
      // ...
    }

    res.status(200).send('OK');
  });
```

---

## 💡 Rwanda-Specific Features to Consider

### 1. Local Language Support
```dart
// Add Kinyarwanda language support
supportedLocales: [
  Locale('en', 'US'), // English
  Locale('fr', 'RW'), // French (official in Rwanda)
  Locale('rw', 'RW'), // Kinyarwanda
],
```

### 2. Phone Number Validation
```dart
// Rwanda phone format: +250 7XX XXX XXX
bool isValidRwandaPhone(String phone) {
  final regex = RegExp(r'^\+250[7][0-9]{8}$');
  return regex.hasMatch(phone);
}
```

### 3. Business Hours
```dart
// Rwanda timezone: UTC+2 (no DST)
const String rwandaTimezone = 'Africa/Kigali';
const int rwandaUTCOffset = 2;
```

---

## 📈 Cost Estimates (Monthly)

### For Moderate Usage in Rwanda

**Firebase (europe-west1):**
- Firestore: Free up to 50K reads/day
- Storage: 5GB free
- Functions: 2M invocations free
- Estimated: $0-10/month initially

**Flutterwave:**
- MTN Mobile Money: 1.5% per transaction
- Airtel Money: 1.5% per transaction
- No monthly fees

**Crypto (Polygon):**
- Transaction fees: $0.01-0.10 each
- Very affordable for Rwanda

**Example Transaction Costs:**
```
Escrow: 100,000 RWF (~$77 USD)

Option 1 - MTN Mobile Money:
Fee: 1,500 RWF ($1.16)

Option 2 - Crypto (USDT):
Fee: 13 RWF ($0.01) on Polygon

Recommendation: Crypto for larger amounts,
Mobile Money for smaller/local
```

---

## 🎯 Launch Strategy for Rwanda

### Phase 1: Soft Launch (Weeks 1-4)
- Launch with crypto only
- Beta test with 10-20 users in Kigali
- Gather feedback

### Phase 2: Mobile Money (Weeks 5-8)
- Add Flutterwave integration
- Start with MTN Mobile Money
- Expand to Airtel Money

### Phase 3: Scale (Weeks 9-12)
- Open to public
- Marketing in Kigali tech community
- Consider KLab, Norrsken House

### Phase 4: Regional Expansion
- Expand to Uganda, Kenya, Tanzania
- Already configured for East Africa!

---

## 📚 Resources for Rwanda

### Developer Community
- **KLab Rwanda:** Kigali's innovation center
- **Norrsken House Kigali:** Startup hub
- **Rwanda ICT Chamber:** Tech industry association

### Payments
- Flutterwave Rwanda: https://flutterwave.com/rw
- BNR (Central Bank): Payment regulations
- Rwanda Revenue Authority: Tax compliance

### Hosting
- Consider: AWS (South Africa region - closest)
- Or: Keep Firebase europe-west1 (good latency)

---

## ✅ Rwanda Setup Checklist

- [ ] Firebase project in europe-west1
- [ ] Flutterwave account (Rwanda)
- [ ] Mobile money test accounts (MTN, Airtel)
- [ ] Phone number validation for Rwanda (+250)
- [ ] Currency support (RWF, USD, USDT, USDC)
- [ ] Offline-first configuration
- [ ] Test with Rwanda phone numbers
- [ ] Comply with BNR regulations

---

**You're building something great for Rwanda! 🇷🇼🚀**

*This configuration optimizes your escrow app for the Rwandan and East African market while maintaining international capabilities.*
