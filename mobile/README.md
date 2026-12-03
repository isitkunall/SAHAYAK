# SAHAYAK mobile app (Flutter, Android) — status: NOT IMPLEMENTED (Increment 0/1)

Only `assets/tutorials/index.json` exists so far. Create the Flutter project **in this folder** (existing files are kept):

```powershell
cd mobile
flutter create --org com.sahayakteam --project-name sahayak --platforms android .
```

## Planned `lib/` layout (feature-first)

```text
lib/
├── main.dart, app.dart                       # ProviderScope, MaterialApp.router, theme, l10n
├── core/
│   ├── config/env.dart                       # API_BASE_URL, APP_SHARED_TOKEN via --dart-define
│   ├── theme/accessible_theme.dart           # ≥20sp text, 64dp targets, high contrast
│   ├── intent/{intent_router.dart, keywords_en.json, keywords_hi.json}
│   └── l10n/{app_en.arb, app_hi.arb}
├── data/
│   ├── app_database.dart                     # sqflite, migrations (schema v1)
│   └── repositories/{reminder,contact,sos_log,settings}_repository.dart
├── services/
│   ├── speech_service.dart, tts_service.dart, pii_masker.dart, api_client.dart
│   ├── notification_service.dart, location_service.dart, sms_channel.dart
└── features/
    ├── onboarding/, settings/, assistant/, tutorials/, scam_check/
    ├── reminders/, contacts/, sos/
    └── advisor/                              # optional (M7)
android/app/src/main/kotlin/.../SmsChannel.kt # SmsManager MethodChannel
android/app/src/main/res/raw/                 # reminder alert clips (EN/HI)
assets/tutorials/                             # 10 tutorials × {en,hi} JSON (schema: docs/content/tutorial.schema.json)
test/                                         # unit + widget tests (pii_masker_test reads datasets/pii_masking_cases.json)
```

## Planned `pubspec.yaml` dependencies

| Package | Purpose |
|---|---|
| `flutter_riverpod` | State management |
| `go_router` | Navigation |
| `flutter_localizations`, `intl` | EN/HI localisation |
| `speech_to_text` | STT |
| `flutter_tts` | TTS |
| `dio` | HTTP client |
| `sqflite`, `path` | SQLite |
| `flutter_local_notifications`, `timezone`, `flutter_timezone` | Offline reminders |
| `geolocator` | Location for SOS |
| `url_launcher` | SMS composer / dialer fallback |
| `receive_sharing_intent` | "Share to SAHAYAK" for scam check |
| `permission_handler` | Runtime permissions |
| `uuid` | Install ID |
| dev: `flutter_test`, `flutter_lints`, `sqflite_common_ffi`, `mocktail` | Testing |

Pin versions with `flutter pub add <pkg>` when each increment starts; check each package's Android minSdk/compileSdk requirements.

## AndroidManifest additions (planned)

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.RECORD_AUDIO"/>
<uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
<uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM"/>
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>
<uses-permission android:name="android.permission.VIBRATE"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-permission android:name="android.permission.SEND_SMS"/>  <!-- Play-restricted: side-load only -->

<application android:allowBackup="false"
             android:networkSecurityConfig="@xml/network_security_config" ...>
  <!-- Share text to SAHAYAK for scam check -->
  <intent-filter>
    <action android:name="android.intent.action.SEND"/>
    <category android:name="android.intent.category.DEFAULT"/>
    <data android:mimeType="text/plain"/>
  </intent-filter>
</application>
```

Use a `debug`-only `network_security_config.xml` that permits cleartext to the LAN dev server; release builds allow HTTPS only.

## Run (once created)

```powershell
flutter run --dart-define=API_BASE_URL=http://192.168.1.10:8000/api/v1 --dart-define=APP_SHARED_TOKEN=dev-token-change-me
flutter test
flutter build apk --release --dart-define=API_BASE_URL=https://<host>/api/v1 --dart-define=APP_SHARED_TOKEN=<token>
```
