# Escrow App - Architecture Overview

## 📐 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Mobile App (Flutter)                    │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐  │
│  │   Auth   │ │ Escrow   │ │ Payment  │ │    Chat      │  │
│  │ Features │ │ Features │ │ Features │ │   Features   │  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────┘  │
│         │            │            │              │          │
│         └────────────┴────────────┴──────────────┘          │
│                      │                                       │
│                State Management (Provider)                   │
│                      │                                       │
└──────────────────────┼───────────────────────────────────────┘
                       │
    ┌──────────────────┼──────────────────┐
    │                  │                  │
    ▼                  ▼                  ▼
┌─────────┐    ┌──────────────┐   ┌─────────────┐
│ Firebase│    │    Stripe    │   │   Web3/     │
│         │    │              │   │ WalletConnect│
│  - Auth │    │ - Payments   │   │             │
│  - DB   │    │ - Connect    │   │ - USDT/USDC │
│  - Storage   │ - Webhooks   │   │ - Polygon   │
│  - Functions │              │   │             │
└─────────┘    └──────────────┘   └─────────────┘
```

---

## 🏛️ Architectural Patterns

### 1. Clean Architecture (Feature-based)

```
lib/
├── core/              # Shared utilities, constants, widgets
├── features/          # Feature modules (independent)
│   ├── auth/
│   │   ├── models/
│   │   ├── providers/  # State management
│   │   ├── screens/    # UI
│   │   └── services/   # Business logic
│   └── escrow/
│       └── ... (same structure)
└── services/          # Global services
```

**Benefits:**
- Clear separation of concerns
- Easy to test
- Scalable and maintainable
- Features can be developed independently

### 2. Provider Pattern (State Management)

```dart
// State flows down, events flow up
┌──────────────┐
│  UI Widget   │ ← Listens to state changes
└──────┬───────┘
       │ triggers
       ▼
┌──────────────┐
│   Provider   │ ← Manages state
└──────┬───────┘
       │ calls
       ▼
┌──────────────┐
│   Service    │ ← Business logic & API calls
└──────────────┘
```

**Example:**
```dart
// 1. User taps "Fund Escrow" button (UI)
// 2. Provider method called: fundEscrow()
// 3. Provider calls Service: StripeService.createPaymentIntent()
// 4. Service returns data
// 5. Provider updates state
// 6. UI rebuilds automatically
```

### 3. Repository Pattern

```dart
// Abstraction layer between business logic and data sources
┌────────────┐
│   Screen   │
└──────┬─────┘
       │
┌──────▼───────┐
│   Provider   │
└──────┬───────┘
       │
┌──────▼─────────┐
│   Repository   │  ← Handles data from multiple sources
└───┬──────┬─────┘
    │      │
┌───▼──┐ ┌─▼─────┐
│ API  │ │ Cache │
└──────┘ └───────┘
```

---

## 🔄 Data Flow Diagrams

### Escrow Creation Flow

```
Buyer                 App                Firebase            Stripe/Crypto
  │                    │                    │                    │
  │  1. Fill form      │                    │                    │
  │ ─────────────────> │                    │                    │
  │                    │ 2. Create doc      │                    │
  │                    │ ──────────────────>│                    │
  │                    │ 3. Doc created     │                    │
  │                    │ <────────────────── │                    │
  │  4. Select payment │                    │                    │
  │ ─────────────────> │                    │                    │
  │                    │ 5. Payment intent  │                    │
  │                    │ ───────────────────────────────────────>│
  │                    │ 6. Client secret   │                    │
  │                    │ <─────────────────────────────────────── │
  │  7. Payment sheet  │                    │                    │
  │ <─────────────────│                    │                    │
  │  8. Enter card     │                    │                    │
  │ ─────────────────> │                    │                    │
  │                    │ 9. Process payment │                    │
  │                    │ ───────────────────────────────────────>│
  │                    │ 10. Payment success│                    │
  │                    │ <─────────────────────────────────────── │
  │                    │ 11. Update status  │                    │
  │                    │ ──────────────────>│                    │
  │  12. Confirmation  │                    │                    │
  │ <─────────────────│                    │                    │
```

### Authentication Flow

```
User                  App                Firebase
  │                    │                    │
  │  1. Enter email    │                    │
  │     & password     │                    │
  │ ─────────────────> │                    │
  │                    │ 2. Sign in request │
  │                    │ ──────────────────>│
  │                    │ 3. Email verification check
  │                    │ <────────────────── │
  │  4. Verify email   │                    │
  │ ─────────────────> │ ──────────────────>│
  │                    │ 5. Token issued    │
  │                    │ <────────────────── │
  │  6. Access granted │                    │
  │ <─────────────────│                    │
```

---

## 🗄️ Database Design

### Firestore Collections Structure

```
firestore/
├── users/{userId}
│   ├── email: string
│   ├── displayName: string
│   ├── kycStatus: enum
│   ├── stripeCustomerId: string
│   ├── walletAddresses: map
│   └── rating: number
│
├── escrows/{escrowId}
│   ├── buyerId: ref → users
│   ├── sellerId: ref → users
│   ├── amount: number
│   ├── currency: string
│   ├── status: enum
│   ├── timeline: array
│   └── paymentDetails: map
│
├── messages/{messageId}
│   ├── escrowId: ref → escrows
│   ├── senderId: ref → users
│   ├── text: string
│   └── createdAt: timestamp
│
├── disputes/{disputeId}
│   ├── escrowId: ref → escrows
│   ├── reason: string
│   ├── evidence: array
│   └── status: enum
│
└── transactions/{transactionId}
    ├── userId: ref → users
    ├── escrowId: ref → escrows
    ├── type: enum
    └── amount: number
```

### Indexes Required

```javascript
// Compound indexes for efficient queries
escrows:
  - buyerId, status
  - sellerId, status
  - createdAt DESC

messages:
  - escrowId, createdAt ASC
  - receiverId, read, createdAt DESC

transactions:
  - userId, createdAt DESC
  - escrowId, createdAt DESC
```

---

## 🔐 Security Architecture

### Multi-layer Security

```
┌────────────────────────────────────────┐
│  Layer 1: Client-side Validation       │
│  - Input validation                    │
│  - Email format, password strength     │
└──────────────┬─────────────────────────┘
               │
┌──────────────▼─────────────────────────┐
│  Layer 2: Firebase Authentication      │
│  - JWT tokens                          │
│  - Session management                  │
│  - 2FA verification                    │
└──────────────┬─────────────────────────┘
               │
┌──────────────▼─────────────────────────┐
│  Layer 3: Firestore Security Rules     │
│  - User can only read own data         │
│  - Transaction participants only       │
│  - Write restrictions                  │
└──────────────┬─────────────────────────┘
               │
┌──────────────▼─────────────────────────┐
│  Layer 4: Cloud Functions Validation   │
│  - Server-side business logic          │
│  - Payment verification                │
│  - Webhook signature validation        │
└────────────────────────────────────────┘
```

### Authentication Flow Security

```dart
// 1. User enters credentials
// 2. Client-side validation
if (!EmailValidator.validate(email)) {
  return 'Invalid email';
}

// 3. Firebase Authentication
final userCredential = await FirebaseAuth.instance
    .signInWithEmailAndPassword(email: email, password: password);

// 4. Check email verification
if (!userCredential.user!.emailVerified) {
  throw Exception('Please verify your email');
}

// 5. Check 2FA if enabled
if (userData['twoFactorEnabled'] == true) {
  // Trigger phone verification
  await verifyPhoneNumber();
}

// 6. Generate session token
final token = await userCredential.user!.getIdToken();

// 7. Store securely
await FlutterSecureStorage().write(key: 'auth_token', value: token);
```

---

## ⚡ Performance Optimizations

### 1. Pagination Strategy

```dart
// Firestore pagination
Query query = FirebaseFirestore.instance
    .collection('escrows')
    .where('buyerId', isEqualTo: userId)
    .orderBy('createdAt', descending: true)
    .limit(20); // Load 20 at a time

// Load more
QuerySnapshot snapshot = await query.get();
DocumentSnapshot lastDoc = snapshot.docs.last;

// Next page
query = query.startAfterDocument(lastDoc).limit(20);
```

### 2. Image Caching

```dart
// Use cached_network_image
CachedNetworkImage(
  imageUrl: userPhotoUrl,
  placeholder: (context, url) => CircularProgressIndicator(),
  errorWidget: (context, url, error) => Icon(Icons.error),
  cacheKey: 'user_$userId',
  maxHeightDiskCache: 400,
)
```

### 3. Lazy Loading

```dart
// Only load heavy features when needed
class EscrowDetailScreen extends StatefulWidget {
  @override
  State createState() => _EscrowDetailScreenState();
}

class _EscrowDetailScreenState extends State<EscrowDetailScreen>
    with AutomaticKeepAliveClientMixin {
  @override
  bool get wantKeepAlive => true; // Keep state when switching tabs

  @override
  Widget build(BuildContext context) {
    super.build(context); // Required for AutomaticKeepAliveClientMixin
    return /* ... */;
  }
}
```

### 4. Offline Support

```dart
// Enable Firestore offline persistence
FirebaseFirestore.instance.settings = Settings(
  persistenceEnabled: true,
  cacheSizeBytes: Settings.CACHE_SIZE_UNLIMITED,
);

// Fetch from cache first, then network
final snapshot = await FirebaseFirestore.instance
    .collection('escrows')
    .doc(escrowId)
    .get(GetOptions(source: Source.cache));

if (!snapshot.exists) {
  // Fallback to network
  final networkSnapshot = await FirebaseFirestore.instance
      .collection('escrows')
      .doc(escrowId)
      .get(GetOptions(source: Source.server));
}
```

---

## 🧪 Testing Strategy

### Testing Pyramid

```
        ┌─────────────┐
        │   Manual    │  ← 5%
        │   Testing   │
        ├─────────────┤
        │     E2E     │  ← 15%
        │   Testing   │
        ├─────────────┤
        │ Integration │  ← 30%
        │   Testing   │
        ├─────────────┤
        │    Unit     │  ← 50%
        │   Testing   │
        └─────────────┘
```

### Unit Tests Example

```dart
// test/features/auth/auth_service_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mockito/mockito.dart';

void main() {
  group('AuthService', () {
    late AuthService authService;
    late MockFirebaseAuth mockAuth;

    setUp(() {
      mockAuth = MockFirebaseAuth();
      authService = AuthService(firebaseAuth: mockAuth);
    });

    test('signIn returns user when credentials are valid', () async {
      // Arrange
      when(mockAuth.signInWithEmailAndPassword(
        email: 'test@example.com',
        password: 'password123',
      )).thenAnswer((_) async => mockUserCredential);

      // Act
      final result = await authService.signIn(
        email: 'test@example.com',
        password: 'password123',
      );

      // Assert
      expect(result, isNotNull);
      expect(result.email, 'test@example.com');
    });
  });
}
```

### Integration Tests Example

```dart
// integration_test/escrow_flow_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  testWidgets('Complete escrow flow', (tester) async {
    // 1. Launch app
    await tester.pumpWidget(MyApp());

    // 2. Login
    await tester.enterText(find.byKey(Key('email_field')), 'buyer@test.com');
    await tester.enterText(find.byKey(Key('password_field')), 'password123');
    await tester.tap(find.text('Login'));
    await tester.pumpAndSettle();

    // 3. Create escrow
    await tester.tap(find.text('New Escrow'));
    await tester.pumpAndSettle();
    // ... rest of test
  });
}
```

---

## 📦 Deployment Architecture

### CI/CD Pipeline

```
┌──────────────┐
│  Git Push    │
└──────┬───────┘
       │
┌──────▼───────┐
│ GitHub       │
│ Actions      │
└──────┬───────┘
       │
   ┌───┴───┐
   │       │
   ▼       ▼
┌────┐  ┌────┐
│Run │  │Run │
│Tests  │Lint│
└──┬─┘  └──┬─┘
   │       │
   └───┬───┘
       │
┌──────▼───────┐
│   Build      │
│ Android/iOS  │
└──────┬───────┘
       │
   ┌───┴───┐
   │       │
   ▼       ▼
┌──────┐ ┌──────┐
│ Play │ │ App  │
│Store │ │Store │
└──────┘ └──────┘
```

### Environment Management

```dart
// lib/core/config/environment.dart
enum Environment { development, staging, production }

class EnvironmentConfig {
  static Environment get current {
    const env = String.fromEnvironment('ENV', defaultValue: 'development');
    return Environment.values.byName(env);
  }

  static String get firebaseProjectId {
    switch (current) {
      case Environment.development:
        return 'escrow-app-dev';
      case Environment.staging:
        return 'escrow-app-staging';
      case Environment.production:
        return 'escrow-app-prod';
    }
  }

  static String get stripePublishableKey {
    switch (current) {
      case Environment.development:
      case Environment.staging:
        return 'pk_test_...';
      case Environment.production:
        return 'pk_live_...';
    }
  }
}

// Run with environment
// flutter run --dart-define=ENV=production
```

---

## 🔄 State Management Flow

### Provider Architecture

```dart
// Model
class EscrowModel {
  final String id;
  final double amount;
  final EscrowStatus status;
  // ...
}

// Provider
class EscrowProvider extends ChangeNotifier {
  final EscrowService _service;
  List<EscrowModel> _escrows = [];
  bool _isLoading = false;

  List<EscrowModel> get escrows => _escrows;
  bool get isLoading => _isLoading;

  Future<void> fetchEscrows() async {
    _isLoading = true;
    notifyListeners();

    _escrows = await _service.getEscrows();

    _isLoading = false;
    notifyListeners();
  }

  Future<void> createEscrow(EscrowModel escrow) async {
    await _service.createEscrow(escrow);
    await fetchEscrows(); // Refresh list
  }
}

// UI
class EscrowListScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Consumer<EscrowProvider>(
      builder: (context, provider, child) {
        if (provider.isLoading) {
          return LoadingIndicator();
        }

        return ListView.builder(
          itemCount: provider.escrows.length,
          itemBuilder: (context, index) {
            return EscrowCard(escrow: provider.escrows[index]);
          },
        );
      },
    );
  }
}

// Main app setup
void main() {
  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => AuthProvider()),
        ChangeNotifierProvider(create: (_) => EscrowProvider()),
        ChangeNotifierProvider(create: (_) => PaymentProvider()),
      ],
      child: MyApp(),
    ),
  );
}
```

---

## 📊 Monitoring & Analytics

### Firebase Analytics Events

```dart
// Track key user actions
await FirebaseAnalytics.instance.logEvent(
  name: 'escrow_created',
  parameters: {
    'amount': 100.50,
    'currency': 'USD',
    'payment_type': 'stripe',
  },
);

await FirebaseAnalytics.instance.logEvent(
  name: 'payment_completed',
  parameters: {
    'escrow_id': escrowId,
    'success': true,
  },
);
```

### Error Tracking (Crashlytics)

```dart
// Catch and log errors
try {
  await riskOperation();
} catch (e, stackTrace) {
  await FirebaseCrashlytics.instance.recordError(
    e,
    stackTrace,
    reason: 'Failed to process payment',
    fatal: false,
  );
}
```

---

## ✅ Architecture Checklist

- [ ] Feature-based folder structure
- [ ] Provider state management
- [ ] Repository pattern for data
- [ ] Clean separation of concerns
- [ ] Comprehensive error handling
- [ ] Offline support with caching
- [ ] Security at multiple layers
- [ ] Pagination for large datasets
- [ ] Image optimization
- [ ] Analytics integration
- [ ] Crash reporting
- [ ] Environment management
- [ ] CI/CD pipeline
- [ ] Unit & integration tests

---

## 📚 Additional Resources

- [Flutter Architecture Samples](https://github.com/brianegan/flutter_architecture_samples)
- [Clean Architecture by Uncle Bob](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Provider Documentation](https://pub.dev/packages/provider)
- [Firebase Best Practices](https://firebase.google.com/docs/guides)

---

**This architecture provides a solid foundation for a scalable, maintainable, and secure escrow application.**
