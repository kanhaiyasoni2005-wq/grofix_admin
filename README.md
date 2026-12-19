# Grofix Admin

Grofix Admin is a Flutter companion app for managing products and orders for Grofix. It uses Firebase for authentication and data, with Provider connecting the screens to their view models.

## What it does

- Manage product data backed by Cloud Firestore.
- Create orders from the admin interface.
- Scan barcodes in the order flow using the device camera.

## Run locally

You need Flutter with Dart 3.10.7 or newer in the 3.x series, a configured Android device or emulator, and access to an authorized Firebase project. For barcode scanning, use a device with a working camera.

```sh
git clone https://github.com/kanhaiyasoni2005-wq/grofix_admin.git
cd grofix_admin
flutter pub get
flutter run
```

The entry point initializes Firebase through `lib/firebase_options.dart`. Use a separate Firebase project for local testing if you do not have access to the existing project. Configure the app with the FlutterFire CLI and set up Authentication, Firestore and Storage with rules appropriate for your test accounts. Do not put Firebase service-account credentials in the app or repository.

## Project layout

| Path | Purpose |
| --- | --- |
| `lib/main.dart` | App startup, Firebase initialization and Provider registration |
| `lib/View/` | Admin screens |
| `lib/ViewModel/` | Product and order state |
| `lib/model/` | Data models |
| `lib/barcode/` | Barcode scanner |
| `assets/images/` | Bundled images |

Run `flutter analyze` to check the code. To smoke-test against a development Firebase project, sign in, open the product screens, then open the add-order screen and try scanning a barcode.
