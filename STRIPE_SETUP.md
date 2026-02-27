# Stripe Setup Guide - Escrow App

## 📋 Overview

This guide covers setting up Stripe for processing fiat currency payments in the Escrow app. We'll use **Stripe Connect** to hold funds in escrow and release them to sellers.

**Estimated Time:** 45-60 minutes

---

## 🎯 What You'll Set Up

1. Stripe Account (Test Mode)
2. Stripe API Keys
3. Stripe Connect (for escrow)
4. Webhooks Configuration
5. Flutter Stripe SDK Integration
6. Cloud Functions for Payment Processing

---

## Step 1: Create Stripe Account

### 1.1 Sign Up
- Visit: https://dashboard.stripe.com/register
- Enter your email and create password
- Verify your email address

### 1.2 Complete Account Setup
1. Business name: `Escrow App` (or your company name)
2. Website: Your website or leave blank for now
3. Skip onboarding for now (we'll use Test Mode)

### 1.3 Activate Test Mode
- In the Stripe Dashboard, toggle "**Test mode**" ON (top right)
- All development will be done in Test Mode
- Test mode uses separate API keys and doesn't process real money

---

## Step 2: Get API Keys

### 2.1 Navigate to API Keys
1. Go to **Developers** → **API keys**
2. You'll see two types of keys:
   - **Publishable key** (starts with `pk_test_`)
   - **Secret key** (starts with `sk_test_`)

### 2.2 Copy Keys
**Publishable Key (Client-side):**
```
pk_test_51O...your_key_here
```
- Used in Flutter app
- Safe to expose in mobile app code
- Used to create payment intents

**Secret Key (Server-side):**
```
sk_test_51O...your_key_here
```
- **NEVER** expose in client code!
- Used only in Cloud Functions
- Has full access to your Stripe account

### 2.3 Store Keys Securely

**For Development (Flutter):**
Create `lib/core/constants/stripe_keys.dart`:
```dart
class StripeKeys {
  // Test keys - safe to commit
  static const String publishableKey = 'pk_test_YOUR_KEY_HERE';

  // Production keys - use environment variables
  // static const String publishableKey = String.fromEnvironment('STRIPE_PUBLISHABLE_KEY');
}
```

**For Cloud Functions:**
```bash
firebase functions:config:set stripe.secret_key="sk_test_YOUR_KEY_HERE"

# Verify
firebase functions:config:get
```

---

## Step 3: Set Up Stripe Connect

Stripe Connect allows us to hold funds and transfer them to sellers.

### 3.1 Enable Connect
1. Go to **Connect** → **Get started**
2. Choose platform type: **Standard** (recommended)
3. Complete the onboarding questions:
   - Platform name: `Escrow App`
   - Description: `Secure escrow platform for buyer-seller transactions`
   - Category: `Marketplace`

### 3.2 Configure Connect Settings
1. Go to **Connect** → **Settings**
2. **Branding:**
   - Upload logo
   - Set brand color
   - Customize onboarding flow

3. **Onboarding:**
   - Required verification: **Minimal** (for test mode)
   - Production will require full KYC

### 3.3 Create Express Account (for sellers)

Sellers will need to create Express accounts to receive payouts:

```dart
// In Cloud Functions
const account = await stripe.accounts.create({
  type: 'express',
  country: 'US',
  email: seller.email,
  capabilities: {
    card_payments: {requested: true},
    transfers: {requested: true},
  },
});
```

---

## Step 4: Configure Payment Flow

### 4.1 Escrow Payment Strategy

We'll use **Separate Charges and Transfers**:

1. **Buyer pays** → Funds go to **platform account** (held in escrow)
2. **Delivery confirmed** → **Transfer funds** to seller's Connect account
3. **Platform takes fee** → Deducted during transfer

### 4.2 Payment Flow Diagram

```
┌─────────┐           ┌──────────────┐           ┌─────────┐
│  Buyer  │ ─ Pays ─> │   Platform   │ ─ After ─>│ Seller  │
│         │           │  (Escrow)    │  Delivery │         │
└─────────┘           └──────────────┘           └─────────┘
     │                       │                         │
  $100.00              $100.00 (held)             $95.00
                       - $5.00 fee                (after fee)
```

### 4.3 Implementation Code

**Create Payment Intent (Client-side):**
```dart
// lib/features/payment/services/stripe_service.dart

Future<String> createPaymentIntent({
  required double amount,
  required String currency,
  required String escrowId,
}) async {
  try {
    // Call Cloud Function to create payment intent
    final result = await FirebaseFunctions.instance
        .httpsCallable('createPaymentIntent')
        .call({
      'amount': (amount * 100).toInt(), // Convert to cents
      'currency': currency.toLowerCase(),
      'escrowId': escrowId,
    });

    return result.data['clientSecret'];
  } catch (e) {
    throw Exception('Failed to create payment intent: $e');
  }
}
```

**Cloud Function to Create Payment Intent:**
```typescript
// firebase/functions/src/stripe-payment.ts

import * as functions from 'firebase-functions';
import Stripe from 'stripe';

const stripe = new Stripe(functions.config().stripe.secret_key, {
  apiVersion: '2023-10-16',
});

export const createPaymentIntent = functions.https.onCall(async (data, context) => {
  // Verify user is authenticated
  if (!context.auth) {
    throw new functions.https.HttpsError('unauthenticated', 'User must be authenticated');
  }

  const { amount, currency, escrowId } = data;

  try {
    const paymentIntent = await stripe.paymentIntents.create({
      amount: amount, // in cents
      currency: currency,
      payment_method_types: ['card'],
      metadata: {
        escrowId: escrowId,
        buyerId: context.auth.uid,
      },
      // Hold funds for up to 7 days
      capture_method: 'manual',
    });

    return {
      clientSecret: paymentIntent.client_secret,
      paymentIntentId: paymentIntent.id,
    };
  } catch (error) {
    console.error('Error creating payment intent:', error);
    throw new functions.https.HttpsError('internal', 'Failed to create payment intent');
  }
});
```

### 4.4 Transfer to Seller

```typescript
// After buyer confirms delivery
export const transferToSeller = functions.https.onCall(async (data, context) => {
  const { escrowId, paymentIntentId, sellerId } = data;

  // Get seller's Connect account ID from Firestore
  const sellerDoc = await admin.firestore().collection('users').doc(sellerId).get();
  const sellerConnectId = sellerDoc.data()?.stripeConnectId;

  if (!sellerConnectId) {
    throw new functions.https.HttpsError('failed-precondition', 'Seller has not connected Stripe');
  }

  // Capture the payment
  await stripe.paymentIntents.capture(paymentIntentId);

  // Get payment intent details
  const paymentIntent = await stripe.paymentIntents.retrieve(paymentIntentId);
  const amount = paymentIntent.amount;

  // Calculate platform fee (5%)
  const platformFee = Math.floor(amount * 0.05);
  const sellerAmount = amount - platformFee;

  // Transfer to seller
  const transfer = await stripe.transfers.create({
    amount: sellerAmount,
    currency: 'usd',
    destination: sellerConnectId,
    metadata: {
      escrowId: escrowId,
    },
  });

  return { success: true, transferId: transfer.id };
});
```

---

## Step 5: Set Up Webhooks

Webhooks notify your backend when payment events occur.

### 5.1 Create Webhook Endpoint
1. Go to **Developers** → **Webhooks**
2. Click **Add endpoint**
3. **Endpoint URL:** `https://YOUR_REGION-YOUR_PROJECT.cloudfunctions.net/stripeWebhook`
4. **Events to send:**
   - `payment_intent.succeeded`
   - `payment_intent.payment_failed`
   - `transfer.created`
   - `transfer.failed`
   - `account.updated`
5. Click **Add endpoint**

### 5.2 Get Webhook Secret
1. Click on your webhook
2. Copy **Signing secret** (starts with `whsec_`)
3. Add to Firebase config:
   ```bash
   firebase functions:config:set stripe.webhook_secret="whsec_YOUR_SECRET"
   ```

### 5.3 Implement Webhook Handler

```typescript
// firebase/functions/src/stripe-webhooks.ts

import * as functions from 'firebase-functions';
import Stripe from 'stripe';
import * as admin from 'firebase-admin';

const stripe = new Stripe(functions.config().stripe.secret_key);
const endpointSecret = functions.config().stripe.webhook_secret;

export const stripeWebhook = functions.https.onRequest(async (req, res) => {
  const sig = req.headers['stripe-signature'] as string;

  let event: Stripe.Event;

  try {
    event = stripe.webhooks.constructEvent(req.rawBody, sig, endpointSecret);
  } catch (err) {
    console.error('Webhook signature verification failed:', err);
    return res.status(400).send(`Webhook Error: ${err}`);
  }

  // Handle the event
  switch (event.type) {
    case 'payment_intent.succeeded':
      const paymentIntent = event.data.object as Stripe.PaymentIntent;
      await handlePaymentSuccess(paymentIntent);
      break;

    case 'payment_intent.payment_failed':
      const failedPayment = event.data.object as Stripe.PaymentIntent;
      await handlePaymentFailure(failedPayment);
      break;

    case 'transfer.created':
      const transfer = event.data.object as Stripe.Transfer;
      await handleTransferCreated(transfer);
      break;

    default:
      console.log(`Unhandled event type ${event.type}`);
  }

  res.json({received: true});
});

async function handlePaymentSuccess(paymentIntent: Stripe.PaymentIntent) {
  const escrowId = paymentIntent.metadata.escrowId;

  // Update escrow status to FUNDED
  await admin.firestore().collection('escrows').doc(escrowId).update({
    status: 'funded',
    'paymentDetails.stripePaymentIntentId': paymentIntent.id,
    updatedAt: admin.firestore.FieldValue.serverTimestamp(),
  });

  // Add to timeline
  await admin.firestore().collection('escrows').doc(escrowId).update({
    timeline: admin.firestore.FieldValue.arrayUnion({
      status: 'funded',
      timestamp: admin.firestore.FieldValue.serverTimestamp(),
      note: 'Payment received and held in escrow',
    }),
  });

  // Send notification to seller
  // (Implement notification logic)
}

async function handlePaymentFailure(paymentIntent: Stripe.PaymentIntent) {
  const escrowId = paymentIntent.metadata.escrowId;

  await admin.firestore().collection('escrows').doc(escrowId).update({
    status: 'payment_failed',
    updatedAt: admin.firestore.FieldValue.serverTimestamp(),
  });

  // Notify buyer of payment failure
}

async function handleTransferCreated(transfer: Stripe.Transfer) {
  const escrowId = transfer.metadata.escrowId;

  await admin.firestore().collection('escrows').doc(escrowId).update({
    status: 'completed',
    completedAt: admin.firestore.FieldValue.serverTimestamp(),
  });

  // Notify both parties
}
```

---

## Step 6: Flutter Integration

### 6.1 Add Stripe Dependencies
```yaml
# pubspec.yaml
dependencies:
  flutter_stripe: ^10.1.0
```

### 6.2 Initialize Stripe
```dart
// lib/main.dart

import 'package:flutter_stripe/flutter_stripe.dart';
import 'package:escrow_app/core/constants/stripe_keys.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Initialize Stripe
  Stripe.publishableKey = StripeKeys.publishableKey;
  Stripe.merchantIdentifier = 'merchant.com.escrowapp';
  await Stripe.instance.applySettings();

  // Initialize Firebase
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );

  runApp(MyApp());
}
```

### 6.3 Payment Screen Example
```dart
// lib/features/payment/screens/fund_escrow_screen.dart

import 'package:flutter/material.dart';
import 'package:flutter_stripe/flutter_stripe.dart';

class FundEscrowScreen extends StatefulWidget {
  final String escrowId;
  final double amount;

  const FundEscrowScreen({
    required this.escrowId,
    required this.amount,
  });

  @override
  _FundEscrowScreenState createState() => _FundEscrowScreenState();
}

class _FundEscrowScreenState extends State<FundEscrowScreen> {
  bool _isProcessing = false;

  Future<void> _handlePayment() async {
    setState(() => _isProcessing = true);

    try {
      // 1. Create payment intent
      final clientSecret = await StripeService().createPaymentIntent(
        amount: widget.amount,
        currency: 'USD',
        escrowId: widget.escrowId,
      );

      // 2. Present payment sheet
      await Stripe.instance.initPaymentSheet(
        paymentSheetParameters: SetupPaymentSheetParameters(
          paymentIntentClientSecret: clientSecret,
          merchantDisplayName: 'Escrow App',
          style: ThemeMode.system,
        ),
      );

      // 3. Display payment sheet
      await Stripe.instance.presentPaymentSheet();

      // 4. Payment successful
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Payment successful! Funds in escrow.')),
      );

      Navigator.pop(context);
    } on StripeException catch (e) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Payment failed: ${e.error.localizedMessage}')),
      );
    } finally {
      setState(() => _isProcessing = false);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Fund Escrow')),
      body: Padding(
        padding: EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            Text(
              'Amount to Pay',
              style: Theme.of(context).textTheme.headlineSmall,
            ),
            SizedBox(height: 8),
            Text(
              '\$${widget.amount.toStringAsFixed(2)}',
              style: Theme.of(context).textTheme.displayMedium,
            ),
            Spacer(),
            ElevatedButton(
              onPressed: _isProcessing ? null : _handlePayment,
              child: _isProcessing
                  ? CircularProgressIndicator()
                  : Text('Pay Now'),
            ),
          ],
        ),
      ),
    );
  }
}
```

---

## Step 7: Test Stripe Integration

### 7.1 Test Card Numbers

Stripe provides test cards:

| Card Number | Scenario |
|-------------|----------|
| `4242 4242 4242 4242` | Successful payment |
| `4000 0000 0000 9995` | Declined card |
| `4000 0027 6000 3184` | Requires authentication (3D Secure) |

**For all cards:**
- Expiry: Any future date (e.g., `12/34`)
- CVC: Any 3 digits (e.g., `123`)
- ZIP: Any 5 digits (e.g., `12345`)

### 7.2 Test Payment Flow
1. Run the app: `flutter run`
2. Create an escrow transaction
3. Click "Fund Escrow"
4. Use test card: `4242 4242 4242 4242`
5. Verify in Stripe Dashboard → Payments
6. Check Firebase webhook was called

### 7.3 Monitor in Dashboard
- **Payments:** See all payment intents
- **Transfers:** See funds transferred to sellers
- **Logs:** Debug webhook deliveries
- **Developers** → **Webhooks:** See webhook event history

---

## 📊 Stripe Pricing

### Transaction Fees
- **Card Payments:** 2.9% + $0.30 per transaction
- **Stripe Connect:** Additional 0.5% for platforms

### Example Transaction
```
Buyer pays: $100.00
Stripe fee: $3.20 (2.9% + $0.30)
Platform receives: $96.80

Platform fee (5%): $5.00
Seller receives: $91.80
```

**Note:** You can choose who pays Stripe fees:
- **Buyer pays:** Add to transaction amount
- **Platform absorbs:** Deduct from platform fee
- **Split:** Share between platform and seller

---

## 🔒 Security Best Practices

1. **Never expose secret keys**
   ```dart
   // ❌ WRONG
   const secretKey = 'sk_test_...';

   // ✅ CORRECT - Use Cloud Functions
   // Secret keys only in backend
   ```

2. **Validate amounts server-side**
   ```typescript
   // Always validate in Cloud Functions
   if (amount < 100) { // $1 minimum
     throw new Error('Amount too small');
   }
   ```

3. **Use webhook signatures**
   ```typescript
   // Always verify webhook signatures
   const event = stripe.webhooks.constructEvent(
     req.rawBody,
     signature,
     endpointSecret
   );
   ```

4. **Implement idempotency**
   ```typescript
   await stripe.paymentIntents.create({
     amount: 1000,
     currency: 'usd',
   }, {
     idempotencyKey: escrowId, // Prevents duplicate charges
   });
   ```

5. **Handle errors gracefully**
   ```dart
   try {
     await Stripe.instance.presentPaymentSheet();
   } on StripeException catch (e) {
     switch (e.error.code) {
       case FailureCode.Canceled:
         // User canceled
         break;
       case FailureCode.Failed:
         // Payment failed
         break;
     }
   }
   ```

---

## 🐛 Troubleshooting

### Issue: "No publishable key provided"
**Solution:**
```dart
// Make sure Stripe is initialized in main.dart
Stripe.publishableKey = StripeKeys.publishableKey;
```

### Issue: "Webhook signature verification failed"
**Solution:**
1. Verify webhook secret is correct
2. Check endpoint URL is accessible
3. Test webhook in Dashboard → Send test webhook

### Issue: "Payment intent requires payment method"
**Solution:**
```typescript
// Create payment intent with automatic_payment_methods
const paymentIntent = await stripe.paymentIntents.create({
  amount: 1000,
  currency: 'usd',
  automatic_payment_methods: {
    enabled: true,
  },
});
```

### Issue: Connect account not found
**Solution:**
- Ensure seller has completed Connect onboarding
- Check `stripeConnectId` exists in Firestore
- Use Stripe Dashboard → Connect to view accounts

---

## ✅ Verification Checklist

Before proceeding:

- [ ] Stripe account created (Test mode ON)
- [ ] API keys obtained (publishable & secret)
- [ ] Stripe Connect enabled
- [ ] Webhook endpoint created and configured
- [ ] Webhook secret stored in Firebase config
- [ ] `flutter_stripe` package installed
- [ ] Stripe initialized in Flutter app
- [ ] Cloud Functions deployed with Stripe integration
- [ ] Test payment successful using test card
- [ ] Webhook receiving events in Dashboard
- [ ] Funds transfer to seller account working

---

## 📚 Additional Resources

- [Stripe Documentation](https://stripe.com/docs)
- [Stripe Connect Guide](https://stripe.com/docs/connect)
- [Flutter Stripe Package](https://pub.dev/packages/flutter_stripe)
- [Stripe Testing](https://stripe.com/docs/testing)
- [Webhook Best Practices](https://stripe.com/docs/webhooks/best-practices)

---

**Next Step:** Proceed to [Crypto Wallet Integration Guide](./CRYPTO_SETUP.md)
