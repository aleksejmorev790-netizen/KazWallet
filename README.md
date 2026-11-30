# 🟣 KazWallet
Non-custodial Polygon wallet for KAZ and wKAZ. Capacitor + Vanilla JS + Ethers.js.

## Features
- Accurate wKAZ balance via direct RPC (bypasses broken Blockscout cache)
- Multi-currency: USD, EUR, KZT, RUB, GBP, TRY
- Smart gas estimation with fallback (never shows "estimation failed")
- Built-in KAZ ⇄ wKAZ bridge with local history
- PIN + biometric security

## Security
No keystore files (.jks/.keystore) or private keys in this repo.

## Where to get the APK

### Option 1 - Download (easiest)
Grab the latest build from the Releases page:
https://github.com/aleksejmorev790-netizen/KazWallet/releases
Download app-debug.apk, install it on your Android phone (allow Install from unknown sources).

### Option 2 - Build it yourself
Requirements: Node.js 18+, Android Studio, JDK 17.

```bash
git clone https://github.com/aleksejmorev790-netizen/KazWallet.git
cd KazWallet
npm install
npx cap sync android
cd android && ./gradlew assembleDebug
```

The finished file will be at:
android/app/build/outputs/apk/debug/app-debug.apk

### Install on phone via USB
```bash
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```
The -r flag keeps your wallet data when updating over an existing install.

### Debug vs Release
app-debug.apk is signed with the debug key - fine for personal use and testing.
For public distribution build a release APK signed with your own keystore.
