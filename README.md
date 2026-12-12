# Currency Converter (with API)

A **Flutter** currency converter that uses live exchange rates from the [Open Exchange Rates](https://openexchangerates.org/) API. It converts from USD to any currency, and between any two currencies.

## Features

- Live exchange rates with USD as the base currency
- Full list of world currencies loaded from the API
- **USD → Any currency** converter
- **Any → Any currency** converter (cross-rate calculation)
- Currency pickers with dropdowns
- Results rounded to 2 decimal places

## How Conversion Works

All rates come back relative to USD.

- **USD → currency:** `amount × rate[currency]`
- **Currency A → Currency B:** `amount ÷ rate[A] × rate[B]`

## Tech Stack

- Flutter / Dart (SDK >= 3.4.3)
- [`http`](https://pub.dev/packages/http)
- Open Exchange Rates API (`latest.json`, `currencies.json`)

## Project Structure

```
lib/
├── function_fetch_and_convert/
│   └── functions_for_fetch.dart   # API calls and conversion functions
├── models/
│   ├── fetching_chracters.dart    # Latest rates model
│   └── fetching_currencys.dart    # Currency list model
├── screen/
│   ├── homepage.dart              # Home screen
│   ├── ucdtoany.dart              # USD → any converter
│   └── anytoany.dart              # Any → any converter
└── main.dart
```

## Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- An emulator or a physical device
- A free App ID from [openexchangerates.org](https://openexchangerates.org/signup/free)

### Installation

```bash
git clone https://github.com/Al-Amin14/Currency_Coverter_-with_api-.git
cd Currency_Coverter_-with_api-
flutter pub get
```

### API Key

The App ID is set in the request URLs in `lib/function_fetch_and_convert/functions_for_fetch.dart`. Replace the `app_id=` value with your own App ID:

```dart
'https://openexchangerates.org/api/latest.json?app_id=YOUR_APP_ID&base=USD...'
```

### Run

```bash
flutter run
```
