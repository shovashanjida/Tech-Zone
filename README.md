# TechZone

A Flutter app for buying electronic devices and putting together your own custom PC.

Many buyers are unsure which parts to choose, what configuration they need and how much to spend. TechZone lets them browse products and assemble a PC build in one place.

## Features

- Email and password sign up and login (Firebase Authentication)
- Product browsing by category, with a menu drawer for brands and types
- PC Builder: add parts to a build, save it, clear it or move it to the cart
- Cart with checkout (cash on delivery)
- Order history
- User profile with log out

## Tech Stack

| Category | Technology |
|---|---|
| Framework | Flutter 3.38.7 |
| Language | Dart 3.10.7 |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| State management | `setState()` |
| IDE | Android Studio |

**Supported platform:** Android

## Getting Started

### Prerequisites

- Flutter SDK 3.38.7
- Android Studio with an emulator, or an Android device
- Git
- A Firebase project

### Installation

```bash
git clone https://github.com/shovashanjida/Tech-Zone.git
cd Tech-Zone
flutter pub get
```

### Firebase Setup

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Enable **Email/Password** sign-in under Authentication.
3. Create a **Cloud Firestore** database.
4. Connect the app with `flutterfire configure`, which generates `lib/firebase_options.dart`. Check that `google-services.json` is in `android/app/`.

### Run

```bash
flutter run
```

## Project Structure

```
lib/
├── data/dummy_products.dart     # Product catalogue (local sample data)
├── models/product.dart          # Product model
├── products/
├── main.dart                    # Entry point, Firebase initialization
├── splash_screen.dart
├── welcome_page.dart
├── login_screen.dart
├── sign_up_screen.dart
├── mainscreen.dart              # Bottom navigation
├── homepage.dart
├── custom_drawer.dart
├── product_list_screen.dart
├── pcbuilderpage.dart
├── saved_builder_page.dart
├── cartpage.dart
├── order.dart                   # Order history
├── profilepage.dart
├── global_variable.dart         # Shared cart and build lists
└── firebase_options.dart
```

## Firestore Structure

| Collection | Fields |
|---|---|
| `orders` | `address`, `creator` (user UID), `date`, `price`, `products` (list of names) |
| `users` | `uid`, `email`, `provider`, `created_at` |

## Carbon Footprint Estimate

Using the Software Carbon Intensity model, the app is estimated at **146 gCO₂e per user per month** (Class B on the project's rating scale). This is a theoretical figure, not a measurement. It assumes 2 hours of daily use, 3.5 W device power, 600 gCO₂e/kWh grid intensity and 20 gCO₂e of monthly embodied emissions.

## Limitations

- Limited offline functionality
- Android only
- No compatibility checks between PC components

## Future Improvements

- Component compatibility checks in PC Builder
- State management with Provider or Riverpod
- Offline support and better data caching
- Order and promotion notifications
- UI improvements and iOS support

## Team (Group 06)

- Shanjida Islam Shova ([@shovashanjida](https://github.com/shovashanjida))
- Susmita Rani Mohonto ([@FaizaSec](https://github.com/FaizaSec))
- Sirazam Munira Faiza ([@SusmitaRaniMohontho](https://github.com/SusmitaRaniMohontho))

Developed for CSE 2100: Software Development II Lab, Department of CSE, Ahsanullah University of Science and Technology, under the supervision of Md. Fahim Ahmed.

## License

See the [LICENSE](LICENSE) file.
