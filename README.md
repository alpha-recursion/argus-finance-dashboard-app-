# Argus

**Know where every rupee goes, without typing every rupee.**

Argus is a personal finance app for Android, built for people who pay mostly through UPI
(Google Pay, PhonePe, Paytm). It picks up spending from bank SMS alerts and statements, shows
where the money goes, and helps you plan income, budgets and savings. Everything stays on the
phone: there is no account, no server and no tracking.

![Platform](https://img.shields.io/badge/platform-Android%207.0%2B-3DDC84)
![Kotlin](https://img.shields.io/badge/Kotlin-2.2-7F52FF)
![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4)
![Version](https://img.shields.io/badge/version-1.0.1-0B51D9)
![License](https://img.shields.io/badge/license-AGPL--3.0-blue)

---

## Features

### Capture spending automatically
- **Bank SMS scan**: read past alerts for the last 7, 14 or 30 days (or since a date), then
  review them grouped by payee before anything is saved.
- **Live capture**: new bank alerts are added as they arrive. Payees you have already
  categorised go straight in; new ones wait for review.
- **Credits, refunds and reversals**: incoming money is flagged for confirmation, a reversal
  cancels the original payment, and credit card bill payments are skipped so nothing is
  counted twice.
- **Teach a new format**: if your bank's SMS isn't recognised, show the app one message and
  it learns the layout.
- **Google Pay statement import**: import the PDF statement from Google Pay. It is read on
  the phone, offline, and checked for duplicates.
- **No double counting**: each SMS and UPI reference is imported only once.

### Understand where money goes
- **Auto-categorise**: offline keyword matching plus learning from your own choices; it also
  spots when a payee is a person rather than a shop.
- **Similar vendors**: "ZEPTO", "Zepto" and "zepto@ybl" are treated as one payee.
- **Insights**: spending by category (donut chart), daily trend, top vendors, and earlier
  months to compare against.
- **Monthly report card**: a graded summary (A+ to D) at the start of each month.

### Plan and control
- **Safe to spend today**: how much you can spend today and for the rest of the pay cycle,
  based on income, spending and money set aside.
- **Budgets**: per category, editable, with salary-based suggestions and an "Overspent" warning.
- **Savings plan**: choose a split (such as 50/30/20), hold savings back from spending, and move
  what's left to Savings at month end.
- **Savings goals**: target amounts with optional dates, weekly plans, on-track status and
  25/50/75/100% milestone celebrations.
- **Round-up jar**: optionally round each expense up to the next ₹10, ₹50 or ₹100 and save the change.
- **Recurring payments**: weekly, monthly and yearly bills and subscriptions with due-date
  reminders.

### Money lent and borrowed
- Track people, money lent or borrowed, and repayments, with balances, due dates, overdue
  flags and settle-up.
- Mark an SMS or an existing transaction as lending so it stays out of your spending.

### Habits
- Daily check-in and review reminders, streaks, challenges and badges, kept light so the app
  is quick to open each day.

### Privacy and safety
- **App lock** with fingerprint, face or the phone's own PIN.
- **Local only**: data lives in an on-device database. SMS are read on the phone and never
  uploaded.
- **Backup, restore and erase**: export everything (including settings) to a JSON file,
  restore it on another phone, or wipe it all.
- **Input checks**: amounts and names are validated so bad data can't get in.

---

## Tech stack

| Area | Library |
|---|---|
| Language | Kotlin 2.2 |
| UI | Jetpack Compose, Material 3, Plus Jakarta Sans |
| Storage | Room (versioned migrations) |
| Background work | WorkManager (reminders) |
| PDF reading | PdfBox-Android |
| Security | AndroidX Biometric |
| Tests | JUnit 4, Robolectric, kotlinx-coroutines-test |

**Project layout** (`app/src/main/java/com/example/`):

```
data/
  local/        Room database, DAOs, entities, settings stores
  sms/          SMS receiver, inbox reader, notifications
  statement/    PDF text extraction
  reminders/    WorkManager reminder workers
  backup/       JSON backup and restore
domain/         Pure Kotlin logic: SMS parsing, budgets, safe-to-spend,
                goals, lending, auto-categorise, recurring, streaks
ui/
  screens/      Home, Transactions, Insights, Goals, Lending, Settings, …
  components/   Charts, cards and the design system
```

Business rules live in `domain/` as plain Kotlin, so they are unit-tested without a device.

---

## Getting started

### Requirements
- Android Studio (recent stable) with Android SDK 36
- JDK 17 or newer
- An Android 7.0+ (API 24) phone or emulator

### Build and run

```bash
git clone https://github.com/alpha-recursion/argus-finance-dashboard-app-.git
cd argus-finance-dashboard-app-
./gradlew installDebug
```

Or open the folder in Android Studio and press **Run**.

### Run the tests

```bash
./gradlew testDebugUnitTest
```

There are 210 unit tests covering SMS parsing, statement import, budgets, goals, lending and more.

### Permissions

| Permission | Why |
|---|---|
| `READ_SMS`, `RECEIVE_SMS` | Read bank alerts to capture transactions (optional; the app works without it) |
| `POST_NOTIFICATIONS` | Reminders and newly captured payments |
| `USE_BIOMETRIC` | App lock |

---

## Supported formats

- **Bank SMS**: Kotak Mahindra Bank and Bank of India built in. Other banks can be added with
  "Teach a format".
- **Statements**: Google Pay PDF.

---

## License

Copyright (C) 2026 alpha-recursion

Argus is free software: you can redistribute it and/or modify it under the terms of the
[GNU Affero General Public License v3.0](LICENSE) as published by the Free Software Foundation.
It is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the
implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
[LICENSE](LICENSE) file for details.

The Plus Jakarta Sans font is licensed under the SIL Open Font License 1.1
(see `licenses/OFL-PlusJakartaSans.txt`).
