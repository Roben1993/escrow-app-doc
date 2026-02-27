# Resume Instructions - Escrow App

## Current Status (Feb 24, 2026)

### ✅ Completed Features:
- Flutter + Firebase setup (both apps build successfully)
- Authentication: login, register, forgot password, verify email
- Home: splash screen, home dashboard
- Wallet: connect, send, receive, swap, buy crypto
- Escrow: create, list, detail, fund, ship, confirm delivery, release, cancel, dispute
- Chat: per-escrow messaging (chat list + chat screen)
- Dispute: create dispute, dispute list, dispute detail
- P2P Trading: full suite (market, create ad, buy, order detail, dispute, merchant application)
- Profile: profile, settings, security, KYC
- Admin panel (escopay_admin): builds successfully

### Project Locations:
- Mobile app: `C:\Users\user\Documents\escrow_app\`
- Admin panel: `C:\Users\user\Documents\escopay_admin\`
- Docs: `C:\Users\user\Documents\escrow_app_docs\`

### Architecture:
- Flutter 3.27.1 / Dart 3.6.0
- State management: Provider
- Navigation: go_router
- Backend: Firebase (Auth + Firestore + Storage)
- Payments: Crypto (web3dart, Polygon USDT/USDC) + Mobile Money (PawaPay)
- Dual-mode: useFirebase flag in AppConstants (local SharedPreferences fallback for dev)

### All Routes:
| Route | File |
|---|---|
| `/escrows` | `escrow/screens/escrow_list_screen.dart` |
| `/escrows/create` | `escrow/screens/create_escrow_screen.dart` |
| `/escrows/:id` | `escrow/screens/escrow_detail_screen.dart` |
| `/chats` | `chat/screens/chat_list_screen.dart` |
| `/chats/:escrowId` | `chat/screens/chat_screen.dart` |
| `/disputes` | `dispute/screens/dispute_list_screen.dart` |
| `/disputes/create/:escrowId` | `dispute/screens/create_dispute_screen.dart` |
| `/disputes/:id` | `dispute/screens/dispute_detail_screen.dart` |
| `/forgot-password` | `auth/screens/forgot_password_screen.dart` |
| `/verify-email` | `auth/screens/verify_email_screen.dart` |

### Completed (Feb 26, 2026):
- Chat & Disputes added to Quick Actions (home_screen.dart) — 3rd row: Chat (purple) + Disputes (red)
- Bottom nav: Wallet → Chats tab; Escrows tab now navigates to /escrows
- Real-time Firestore listeners on EscrowListScreen (buyerUid + sellerUid streams, silent refresh)
- FCM pending notification consumed in HomeScreen.initState → navigates to escrow on tap
- isDevelopment=false, enableLogging=false (production mode)
- Release App Bundle build triggered: build/app/outputs/bundle/release/app-release.aab

### Next Steps:
- Sign the .aab with a keystore and upload to Google Play Console
- Test push notifications end-to-end on a real device (FCM token saved to Firestore users/{uid}.fcmToken)
- Set up Firestore security rules before going live (restrict read/write to authenticated users)
