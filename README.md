# 💰 Personal Expense Tracker

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

A modern Flutter-based personal expense management application for Android. The application connects to an existing Google Form and Google Spreadsheet to display expenses, income, financial summaries, and analytics in real time.

## 📌 Project Overview

The Expense Tracker helps users monitor daily spending, manage financial records, analyze expenses, and generate reports.

The application uses Google Sheets as its primary data source. Users submit expenses through an existing Google Form, and the application fetches the latest records from the linked spreadsheet.

### Existing Resources

| Resource | Link |
|---|---|
| Google Form | https://forms.gle/JD7ypjvWxPuPgmdX6 |
| Google Spreadsheet | https://docs.google.com/spreadsheets/d/17FejeKqvjGAN0LThElSasgRUnD_4QZ0L8dxuzSW6sq8/edit?usp=sharing |
| Expense CSV | Daily Expense Tracker - November_26.csv |

## 🚀 Features

### 1. Dashboard
- Total income
- Total expenses
- Available balance
- Today's expenses
- Monthly expenses
- Transaction count
- Monthly spending charts
- Recent transactions
- Last synchronization time

### 2. Transaction Management
- View all transactions
- Search transactions
- Filter by expense category
- Filter by payment source
- Filter by date range
- Filter by debit and credit
- Sort transactions by date
- View transaction details

**Note:** The application is read-only. It does not modify or delete spreadsheet records.

### 3. Analytics
- Daily expense analysis
- Weekly expense analysis
- Monthly expense analysis
- Yearly expense analysis
- Category-wise spending
- Payment-source breakdown
- Necessary versus unnecessary expenses
- Income versus expense comparison

### 4. Reports
- Monthly financial reports
- Category-wise reports
- Payment-source reports
- PDF export
- CSV export

### 5. Offline Support
- Local data caching
- View previously synchronized transactions offline
- Automatic synchronization when online
- Manual refresh
- Last synchronization timestamp

### 6. Settings
- Google account information
- Light and dark themes
- INR currency formatting
- Synchronization settings
- Logout

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Android application development |
| Dart | Programming language |
| Material 3 | UI design |
| Google Sign-In | User authentication |
| Google Sheets API | Spreadsheet integration |
| Provider | State management |
| Hive | Offline data storage |
| fl_chart | Financial charts |
| HTTP | API communication |
| intl | Date and currency formatting |
| pdf | PDF report generation |
| csv | CSV export |

## 📂 Project Structure

```text
expense_tracker/
│
├── android/
├── assets/
│   ├── images/
│   ├── icons/
│   └── fonts/
│
├── lib/
│   ├── main.dart
│   │
│   ├── config/
│   │   ├── app_config.dart
│   │   └── theme_config.dart
│   │
│   ├── models/
│   │   ├── transaction_model.dart
│   │   ├── dashboard_model.dart
│   │   └── category_model.dart
│   │
│   ├── services/
│   │   ├── google_auth_service.dart
│   │   ├── google_sheets_service.dart
│   │   ├── cache_service.dart
│   │   └── export_service.dart
│   │
│   ├── repositories/
│   │   └── expense_repository.dart
│   │
│   ├── providers/
│   │   ├── auth_provider.dart
│   │   ├── expense_provider.dart
│   │   ├── dashboard_provider.dart
│   │   └── theme_provider.dart
│   │
│   ├── screens/
│   │   ├── splash/
│   │   ├── login/
│   │   ├── dashboard/
│   │   ├── transactions/
│   │   ├── analytics/
│   │   ├── reports/
│   │   └── settings/
│   │
│   ├── widgets/
│   │   ├── summary_card.dart
│   │   ├── transaction_tile.dart
│   │   ├── expense_chart.dart
│   │   └── filter_bottom_sheet.dart
│   │
│   └── utils/
│       ├── date_helper.dart
│       ├── currency_helper.dart
│       └── calculation_helper.dart
│
├── test/
├── pubspec.yaml
├── LICENSE
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Install the following tools:

- Flutter SDK
- Dart SDK
- Android Studio
- Android SDK
- Visual Studio Code (optional)
- Git (optional)

Verify Flutter installation:

```bash
flutter doctor
```

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate into the project:

```bash
cd expense_tracker
```

### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Configure Google Cloud

1. Open Google Cloud Console:
   https://console.cloud.google.com/
2. Create a Google Cloud project.
3. Enable Google Sheets API.
4. Configure OAuth consent screen.
5. Create Android OAuth credentials.
6. Configure the application package name.
7. Add the required SHA-1 fingerprint.
8. Configure Google Sign-In.

### 4. Configure Spreadsheet Access

Spreadsheet ID:

```text
17FejeKqvjGAN0LThElSasgRUnD_4QZ0L8dxuzSW6sq8
```

Required OAuth scope:

```text
https://www.googleapis.com/auth/spreadsheets.readonly
```

The authenticated Google account must have permission to view the spreadsheet.

The actual worksheet tab name and data range must be verified before configuring the application.

### 5. Run the Application

Connect an Android device or start an emulator.

```bash
flutter devices
```

Run:

```bash
flutter run
```

## 🔄 Data Synchronization Workflow

```text
Google Form
     |
     v
Google Spreadsheet
     |
     v
Google Sheets API
     |
     v
Flutter Data Service
     |
     v
Expense Repository
     |
     v
Provider
     |
     v
Dashboard / Transactions / Analytics
```

### Synchronization Rules

1. Google Form receives expense submissions.
2. Google Spreadsheet stores submitted records.
3. Flutter requests spreadsheet data using authenticated read-only access.
4. The application converts spreadsheet rows into transaction models.
5. The repository stores the latest successful response locally.
6. The application displays synchronized or cached records.

Google Sheets remains the primary source of truth.

## 📊 Spreadsheet Data Structure

The existing CSV contains these columns:

| Column | Description |
|---|---|
| Timestamp | Transaction date and time |
| Expense Type | Expense category |
| Description | Transaction description |
| Debit | Amount spent |
| Credit | Amount received |
| Payment Source | Payment account or method |
| Was this expense necessary? | Yes / No / Maybe |

Completely blank rows and unused unnamed columns should be ignored.

## 🧮 Financial Calculations

| Metric | Formula |
|---|---|
| Total Income | SUM(Credit) |
| Total Expenses | SUM(Debit) |
| Balance | Total Income - Total Expenses |
| Daily Expenses | Sum of today's Debit |
| Monthly Expenses | Sum of Debit for selected month |
| Transaction Count | Number of valid transactions |

All financial amounts should be formatted in Indian Rupees (₹).

Empty numeric values should be treated as zero.

## 🔐 Security

- Use Google OAuth authentication.
- Request only read-only spreadsheet permission.
- Never embed private service-account credentials in the APK.
- Do not expose access tokens in logs.
- Store sensitive local credentials securely.
- Handle expired authentication sessions.
- Do not implement spreadsheet write or delete operations.

## 📱 Android Build

### Debug APK

```bash
flutter build apk --debug
```

### Release APK

```bash
flutter build apk --release
```

### Split APKs by Architecture

```bash
flutter build apk --release --split-per-abi
```

Generated APK location:

```text
build/app/outputs/flutter-apk/
```

## 🧪 Testing

Run unit and widget tests:

```bash
flutter test
```

Check project dependencies:

```bash
flutter pub get
```

Analyze code:

```bash
flutter analyze
```

### Testing Checklist

- [ ] Google authentication
- [ ] Spreadsheet read access
- [ ] Transaction parsing
- [ ] Empty debit and credit handling
- [ ] Dashboard calculations
- [ ] Category filtering
- [ ] Date filtering
- [ ] Analytics calculations
- [ ] Offline caching
- [ ] Synchronization
- [ ] PDF export
- [ ] CSV export
- [ ] Android release build

## 🗺️ Development Roadmap

| Phase | Development Task | Status |
|---|---|---|
| 1 | Flutter project setup | Planned |
| 2 | Google authentication | Planned |
| 3 | Google Sheets integration | Planned |
| 4 | Transaction management | Planned |
| 5 | Dashboard development | Planned |
| 6 | Analytics and charts | Planned |
| 7 | Offline synchronization | Planned |
| 8 | Reports and export | Planned |
| 9 | Testing and optimization | Planned |
| 10 | Android APK release | Planned |

## 🎯 Project Goals

The main goal is to create a simple, reliable, and premium personal finance application that makes expense tracking and financial analysis easier.

The application will use the existing Google Form and Google Spreadsheet without requiring users to change their existing expense submission workflow.

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

**Project:** Personal Expense Tracker  
**Platform:** Android  
**Framework:** Flutter  
**Data Source:** Google Sheets  
**Input Method:** Google Forms  
**Access Mode:** Read-only  
**License:** MIT
