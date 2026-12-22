# Spender

**Spender** (by **Skyloop**) is a calm, privacy-first personal finance and expense tracker for Android. Built with Kotlin, Jetpack Compose (Material 3), Room, SQLCipher, and WorkManager — 100% offline with zero tracking and zero accounts.

## Download

Get the latest signed release from [GitHub Releases](https://github.com/anukavilochana/spender/releases/latest):

- **`Spender-v1.0.1-arm64.apk`** (8.2 MB) — Recommended for most modern Android phones (64-bit)

*Requires Android 8.0 (API 26) or higher.*

## Features

- **100% Local & Encrypted Storage:** All transactions, budgets, savings goals, debts, and reminders are stored strictly on-device in an encrypted Room database powered by SQLCipher, with keys protected by the Android Keystore.
- **Biometric App Lock:** Optional Fingerprint, Face, or Device PIN unlock using AndroidX `BiometricPrompt`.
- **White & Mint Liquid Glass Design:** Light-only interface using `Plus Jakarta Sans` and soft emerald/mint surfaces.
- **Budget Meter & Smart Money Hub (`Plan`):**
  - Hero circular monthly spend meter with 30-day transaction history.
  - Per-category monthly spending limits with automatic 80% and 100% status bar alerts.
  - Savings goals with animated circular rings and fund/withdraw tracking.
  - Lent & Borrowed debt tracker with automatic linked due-date notifications.
- **Monthly Trends:** Month-by-month switcher, 6-month trend bar chart, category breakdown, and itemized history.
- **Local Encrypted Backup & Restore:** Export and restore all app data via the Android Storage Access Framework (SAF) using AES-256-GCM encryption.
- **Silent Update Checks:** Periodic background check via WorkManager against GitHub releases metadata with zero idle battery drain.

## Privacy & Security

- No accounts, no cloud sync, no ads, and no analytics tracking.
- Feedback submission (optional) uses Optional feedback form does not send your financial data, injected at build time via `.env` / `BuildConfig`.

## Tech Stack

- **Language:** Kotlin
- **UI:** Jetpack Compose (Material 3)
- **Database:** Room + SQLCipher (Android Keystore)
- **Background Tasks:** WorkManager
- **Security:** AndroidX BiometricPrompt & AES-256-GCM backups

## License

Copyright © 2026 **Skyloop**. All rights reserved.
*(Note: If you open-source the code under GPL-3.0 or MIT, replace this line with that license.)*
