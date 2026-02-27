# Firebase Setup Guide - Escrow App

## 📋 Overview

This guide will walk you through setting up Firebase for the Escrow mobile app. Firebase provides authentication, database, storage, and cloud functions for our backend.

**Estimated Time:** 30-45 minutes

---

## 🎯 What You'll Set Up

1. Firebase Project
2. Firebase Authentication (Email/Password + Phone)
3. Cloud Firestore Database
4. Firebase Storage
5. Cloud Functions
6. Firebase Cloud Messaging
7. Android & iOS Configuration

---

## Step 1: Create Firebase Project

### 1.1 Go to Firebase Console
- Visit: https://console.firebase.google.com
- Sign in with your Google account

### 1.2 Create New Project
1. Click "**Add project**"
2. **Project name:** `escrow-app` (or your preferred name)
3. **Project ID:** Will be auto-generated (note this down!)
4. Click "**Continue**"

### 1.3 Google Analytics (Optional)
- Enable Google Analytics: **Recommended** for monitoring
- Select or create Analytics account
- Click "**Create project**"
- Wait for project creation (~30 seconds)

### 1.4 Select Billing Plan
- **Spark Plan (Free):** Good for development
  - 50K reads/day, 20K writes/day
  - 5GB storage
  - 2M Cloud Function invocations/month

- **Blaze Plan (Pay as you go):** Required for production
  - Needed for Cloud Functions with external API calls
  - Needed for Stripe integration
  - **Recommended** even for development

**💡 Tip:** Start with Spark plan, upgrade to Blaze when deploying Cloud Functions.

---

## Step 2: Enable Firebase Authentication

### 2.1 Navigate to Authentication
1. In Firebase Console, click "**Authentication**" in left menu
2. Click "**Get started**"

### 2.2 Enable Email/Password
1. Go to "**Sign-in method**" tab
2. Click on "**Email/Password**"
3. Enable both:
   - ✅ **Email/Password**
   - ✅ **Email link (passwordless sign-in)** (optional)
4. Click "**Save**"

### 2.3 Enable Phone Authentication (for 2FA)
1. Still in "Sign-in method" tab
2. Click on "**Phone**"
3. Enable it
4. Click "**Save**"

**Note:** Phone auth has quotas:
- **Spark Plan:** 10K verifications/month
- **Blaze Plan:** First 10K free, then $0.01 per verification

### 2.4 Configure Authorized Domains
1. Go to "**Settings**" tab
2. Under "Authorized domains", your localhost and Firebase domains are pre-authorized
3. Add your production domain when deploying

---

## Step 3: Set Up Cloud Firestore

### 3.1 Create Firestore Database
1. Click "**Firestore Database**" in left menu
2. Click "**Create database**"

### 3.2 Choose Location
1. Select "**Start in production mode**" (we'll add rules later)
2. Choose **location closest to your users:**
   - `us-central1` (Iowa) - US East/Central
   - `europe-west1` (Belgium) - Europe
   - `asia-southeast1` (Singapore) - Asia
3. Click "**Enable**"

**⚠️ IMPORTANT:** Location cannot be changed after creation!

### 3.3 Create Collections
We'll create these collections through code, but here's the structure:

```
Firestore Database
├── users/
│   └── {userId}/
│       ├── email, displayName, photoURL
│       ├── kycStatus, kycDocuments
│       ├── twoFactorEnabled
│       ├── stripeCustomerId, stripeConnectId
│       └── walletAddresses
│
├── escrows/
│   └── {escrowId}/
│       ├── title, description, amount, currency
│       ├── buyerId, sellerId, status
│       ├── paymentDetails, shippingInfo
│       └── timeline[]
│
├── messages/
│   └── {messageId}/
│       ├── escrowId, senderId, receiverId
│       ├── text, attachments[], read
│       └── createdAt
│
├── disputes/
│   └── {disputeId}/
│       ├── escrowId, raisedBy, reason
│       ├── description, evidence[], status
│       └── resolution
│
└── transactions/
    └── {transactionId}/
        ├── userId, escrowId, type, amount
        ├── currency, status, paymentMethod
        └── metadata
```

### 3.4 Set Up Security Rules
1. Go to "**Rules**" tab
2. Replace with these initial rules:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Helper functions
    function isAuthenticated() {
      return request.auth != null;
    }

    function isOwner(userId) {
      return isAuthenticated() && request.auth.uid == userId;
    }

    // Users collection
    match /users/{userId} {
      // Users can read their own data
      allow read: if isOwner(userId);

      // Users can create their own profile during signup
      allow create: if isOwner(userId);

      // Users can update their own profile
      allow update: if isOwner(userId);

      // Only admins can delete (we'll add admin check later)
      allow delete: if false;
    }

    // Escrows collection
    match /escrows/{escrowId} {
      // Anyone authenticated can read escrows they're involved in
      allow read: if isAuthenticated() && (
        resource.data.buyerId == request.auth.uid ||
        resource.data.sellerId == request.auth.uid
      );

      // Only buyers can create escrows
      allow create: if isAuthenticated() &&
        request.resource.data.buyerId == request.auth.uid;

      // Both buyer and seller can update (with restrictions)
      allow update: if isAuthenticated() && (
        resource.data.buyerId == request.auth.uid ||
        resource.data.sellerId == request.auth.uid
      );

      // Only completed escrows can be deleted, and only by participants
      allow delete: if false; // Disable deletion
    }

    // Messages collection
    match /messages/{messageId} {
      // Users can read messages they sent or received
      allow read: if isAuthenticated() && (
        resource.data.senderId == request.auth.uid ||
        resource.data.receiverId == request.auth.uid
      );

      // Users can create messages they send
      allow create: if isAuthenticated() &&
        request.resource.data.senderId == request.auth.uid;

      // Users can update messages to mark as read
      allow update: if isAuthenticated() &&
        resource.data.receiverId == request.auth.uid;
    }

    // Disputes collection
    match /disputes/{disputeId} {
      // Users can read disputes they're involved in
      allow read: if isAuthenticated();

      // Users can create disputes for escrows they're part of
      allow create: if isAuthenticated();

      // Only admins can update disputes (resolution)
      // For now, we'll handle this via Cloud Functions
      allow update: if false;
    }

    // Transactions collection
    match /transactions/{transactionId} {
      // Users can read their own transactions
      allow read: if isAuthenticated() &&
        resource.data.userId == request.auth.uid;

      // Transactions are created via Cloud Functions only
      allow create, update, delete: if false;
    }
  }
}
```

3. Click "**Publish**"

---

## Step 4: Set Up Firebase Storage

### 4.1 Create Storage Bucket
1. Click "**Storage**" in left menu
2. Click "**Get started**"
3. Choose "**Start in production mode**"
4. Select same location as Firestore
5. Click "**Done**"

### 4.2 Set Up Storage Rules
1. Go to "**Rules**" tab
2. Replace with:

```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {

    // KYC Documents - users can upload their own
    match /kyc/{userId}/{document} {
      allow read, write: if request.auth != null &&
        request.auth.uid == userId;
    }

    // Chat attachments
    match /chat/{escrowId}/{messageId}/{filename} {
      allow read: if request.auth != null;
      allow write: if request.auth != null &&
        request.resource.size < 5 * 1024 * 1024; // 5MB limit
    }

    // Dispute evidence
    match /disputes/{disputeId}/{filename} {
      allow read: if request.auth != null;
      allow write: if request.auth != null &&
        request.resource.size < 10 * 1024 * 1024; // 10MB limit
    }

    // Profile pictures
    match /profiles/{userId}/{filename} {
      allow read: if true; // Public read
      allow write: if request.auth != null &&
        request.auth.uid == userId &&
        request.resource.size < 2 * 1024 * 1024; // 2MB limit
    }
  }
}
```

3. Click "**Publish**"

---

## Step 5: Configure Flutter App

### 5.1 Install Firebase CLI
```bash
npm install -g firebase-tools
firebase login
```

### 5.2 Install FlutterFire CLI
```bash
dart pub global activate flutterfire_cli
```

### 5.3 Configure Flutter App
```bash
cd escrow_app
flutterfire configure
```

This command will:
1. Prompt you to select your Firebase project
2. Select platforms (Android, iOS, Web)
3. Generate `firebase_options.dart`
4. Download config files

### 5.4 Verify Files Created
- ✅ `lib/firebase_options.dart`
- ✅ `android/app/google-services.json`
- ✅ `ios/Runner/GoogleService-Info.plist`

---

## Step 6: Set Up Cloud Functions

### 6.1 Install Node.js
- Download from: https://nodejs.org/ (v18 LTS recommended)

### 6.2 Initialize Cloud Functions
```bash
cd escrow_app
firebase init functions
```

Choose:
- Language: **TypeScript**
- ESLint: **Yes**
- Install dependencies: **Yes**

### 6.3 Upgrade to Blaze Plan (Required)
Cloud Functions with external API calls (Stripe) require Blaze plan:

1. Go to Firebase Console
2. Click gear icon → "**Usage and billing**"
3. Click "**Modify plan**"
4. Select "**Blaze**" plan
5. Add payment method

**💰 Cost Estimate:**
- First 2M invocations/month: **Free**
- After that: **$0.40 per million invocations**
- For development: Usually stays within free tier

### 6.4 Install Function Dependencies
```bash
cd functions
npm install stripe
npm install @types/stripe --save-dev
npm install cors
npm install express
```

---

## Step 7: Set Up Firebase Cloud Messaging (FCM)

### 7.1 Enable Cloud Messaging
1. In Firebase Console, click "**Cloud Messaging**"
2. Cloud Messaging is automatically enabled

### 7.2 Get Server Key
1. Go to Project Settings → "**Cloud Messaging**" tab
2. Copy "**Server key**" (for sending notifications)
3. Store securely (you'll need this in Cloud Functions)

### 7.3 Configure Android
1. `android/app/build.gradle` already configured by FlutterFire

### 7.4 Configure iOS
1. Go to Apple Developer Console
2. Create APNs key
3. Upload to Firebase: Project Settings → Cloud Messaging → iOS

---

## Step 8: Test Firebase Connection

### 8.1 Create Test User
```bash
# In Firebase Console
# Go to Authentication → Users → Add user
# Email: test@example.com
# Password: TestPassword123!
```

### 8.2 Run Flutter App
```bash
flutter run
```

### 8.3 Verify Connection
- Check Firebase Console → Authentication → Users
- New user should appear after registration
- Check Firestore → users collection for user data

---

## 📊 Firebase Quotas & Limits

### Spark Plan (Free)
| Service | Daily Limit |
|---------|-------------|
| Firestore Reads | 50,000 |
| Firestore Writes | 20,000 |
| Storage | 5 GB |
| Cloud Functions | 2M invocations/month |
| Phone Auth | 10K verifications/month |

### Blaze Plan (Pay-as-you-go)
| Service | Free Tier | After Free Tier |
|---------|-----------|-----------------|
| Firestore Reads | 50K/day | $0.06 per 100K |
| Firestore Writes | 20K/day | $0.18 per 100K |
| Storage | 5 GB | $0.026 per GB |
| Cloud Functions | 2M invocations | $0.40 per million |

---

## 🔒 Security Best Practices

1. **Never expose Firebase config in public repos**
   - Add `firebase_options.dart` to `.gitignore` if it contains sensitive data
   - Use environment variables for secrets

2. **Use Security Rules effectively**
   - Start restrictive, loosen as needed
   - Test rules using Firebase Rules Playground

3. **Enable App Check (Recommended)**
   ```bash
   # Prevents unauthorized access to Firebase services
   # Go to Firebase Console → App Check → Register app
   ```

4. **Monitor Usage**
   - Set up billing alerts
   - Monitor Firebase Console → Usage tab
   - Enable quota notifications

5. **Backup Firestore Data**
   - Set up automated exports (Blaze plan only)
   - Go to Firestore → Import/Export

---

## 🐛 Troubleshooting

### Issue: "Default FirebaseApp is not initialized"
**Solution:**
```dart
// In main.dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
  runApp(MyApp());
}
```

### Issue: "google-services.json not found"
**Solution:**
1. Download from Firebase Console → Project Settings → Your Android app
2. Place in `android/app/google-services.json`
3. Run `flutter clean && flutter pub get`

### Issue: Cloud Functions not deploying
**Solution:**
```bash
# Check Node.js version
node --version  # Should be 18+

# Reinstall dependencies
cd functions
rm -rf node_modules
npm install

# Deploy with verbose logging
firebase deploy --only functions --debug
```

### Issue: Firestore permission denied
**Solution:**
- Check Security Rules
- Ensure user is authenticated
- Verify `request.auth.uid` matches document owner

---

## ✅ Verification Checklist

Before proceeding to the next phase, ensure:

- [ ] Firebase project created
- [ ] Authentication enabled (Email & Phone)
- [ ] Firestore database created with security rules
- [ ] Storage bucket created with rules
- [ ] Firebase CLI installed and logged in
- [ ] FlutterFire configured (firebase_options.dart created)
- [ ] google-services.json in android/app/
- [ ] GoogleService-Info.plist in ios/Runner/
- [ ] Cloud Functions initialized
- [ ] Billing plan configured (Blaze recommended)
- [ ] Test user created and can authenticate

---

## 📚 Additional Resources

- [Firebase Documentation](https://firebase.google.com/docs)
- [FlutterFire Documentation](https://firebase.flutter.dev/)
- [Firestore Security Rules](https://firebase.google.com/docs/firestore/security/get-started)
- [Cloud Functions Guide](https://firebase.google.com/docs/functions)

---

**Next Step:** Proceed to [Stripe Setup Guide](./STRIPE_SETUP.md)
