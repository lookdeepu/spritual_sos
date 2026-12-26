# Spiritual SOS

*Small words. A little more light.*

Spiritual SOS is a cross-platform spiritual wellbeing app built around **I Thee** — a calm, personal space for scripture-rooted affirmations, daily intentions and moments of reflection.

The product direction is to bring the familiar, highly personal daily-affirmation experience into a spiritually grounded setting. Users can discover affirmations, make them their own, revisit meaningful messages and receive gentle reminders throughout the day.

The app is built with **Flutter** for Android, iOS and the web. Its spiritual content draws from four traditions: the **Bible**, the **Bhagavad Gita**, the **Quran** and the **Guru Granth Sahib**.

> **Product principle:** encourage and support; never pressure, judge or replace professional care. Content should be respectful, inclusive and clearly attributed to its source.

---

## Product scope — I Thee

### Core experience

- **Personal welcome and onboarding:** introduce the purpose of Spiritual SOS and let people choose a preferred spiritual tradition, or explore all traditions. The choice personalises the default content and can be changed later.
- **Daily affirmations and intentions:** present concise, positive, spiritually grounded statements for everyday encouragement.
- **Browse and discover:** explore content by spiritual source and by life themes such as gratitude, courage, peace, hope, confidence, patience and resilience.
- **Personal affirmation space:** save favourites, revisit previously received messages and build a personal collection.
- **Reflection and journaling:** pair selected affirmations with a prompt and an optional private note.
- **Gentle reminders:** allow people to choose reminder times and the content source they prefer. Notifications should be supportive, configurable and easy to pause.
- **Personalisation:** support a personal name, preferred tradition, appearance settings and a calm reading experience.
- **Responsive experience:** provide a mobile-first app and a useful desktop/web layout.

### Experience roadmap

The following items define the intended I Thee experience. They are roadmap goals unless explicitly listed under **Current foundation** below.

| Capability | Intended experience |
| --- | --- |
| Affirmation library | Curated, searchable affirmations grouped by themes and spiritual source |
| Personalisation | Choose themes, preferred sources, display styles and reminder preferences |
| Visual backgrounds | Calm, selectable backgrounds that keep the affirmation readable |
| Audio experience | Optional calming ambient audio or soundscapes, with clear playback controls |
| Home-screen widgets | At-a-glance affirmation widgets where supported by the platform |
| Reminder schedule | Multiple user-selected reminders, quiet hours and easy pause/resume |
| Daily practice | A lightweight routine for reading, reflecting and saving affirmations |
| Personal history | Received items, saved items and reflections in one private place |

### Content and experience guardrails

- Write original affirmation copy; do not present an interpretation as a direct scripture quotation.
- Display accurate source references whenever a verse or passage is quoted.
- Keep quotations and commentary distinguishable.
- Respect the context and meaning of each spiritual tradition; avoid mixing sources in a way that changes their meaning.
- Make the experience useful without requiring an account.
- Keep personal notes and saved content private by default.
- Avoid manipulative engagement patterns, excessive notifications and intrusive advertising.
- Provide accessible typography, contrast, screen-reader labels and reduced-motion-friendly interactions.

---

## Current foundation

The repository already contains a working Flutter foundation with:

- Welcome flow and a one-time preference for Christian, Hindu, Muslim, Sikh or no particular tradition.
- Home, History and Profile areas, plus navigation for mobile and desktop.
- A daily message experience with source filters and the ability to show another message.
- A message detail view with source citation, save, share and reflection note.
- Received-message history and saved messages.
- Daily scheduled notifications on Android and iOS, and Web Push reminders on the website.
- Light and dark themes.
- Offline support for the web after the first visit.
- Local storage for personal settings, saved messages, reflections and history.

The current content dataset contains **80 sample quotations (20 per source)**. It is a starter dataset, not a complete or exhaustive spiritual library.

**Important distinction:** the current implementation is a scripture-message and reflection foundation. The broader affirmation library, theme discovery, custom backgrounds, optional audio and home-screen widgets are part of the target scope and should not be described as shipped until implemented and tested.

---

## Platforms

- Android
- iOS
- Web (responsive mobile and desktop layouts)

Live website: https://varmavinay.github.io/spritual_sos/

---

## Getting started

Requires the [Flutter SDK](https://docs.flutter.dev/get-started/install) (stable channel, Dart 3.13+).

```bash
flutter pub get

flutter run -d chrome     # website
flutter run -d android    # Android device / emulator
flutter run -d ios        # iPhone / simulator (needs a Mac with Xcode)
flutter test
```

### Building releases

```bash
flutter build web --release --base-href /spritual_sos/   # output: build/web
flutter build apk --release                              # or: flutter build appbundle
flutter build ipa --release                              # on macOS
```

The website talks to the push server at the URL in `lib/services/web_push/web_push_web.dart`. To use a different server, build with `--dart-define=PUSH_SERVER_URL=https://...`.

Before publishing to the stores:

- Change the Android `applicationId` in `android/app/build.gradle.kts` and the iOS bundle identifier in Xcode (both currently use `com.example.*`).
- Set up a release signing config for Android and a development team for iOS.
- Review privacy disclosures, notification permissions, content attribution and store listing assets.

### App icons

The icon is drawn in code from the welcome-screen emblem (`tool/render_icon_test.dart`), then copied to every platform:

```bash
flutter test tool/render_icon_test.dart   # writes assets/icon/icon.png + foreground.png
dart run flutter_launcher_icons
```

---

## Push server — website reminders

Browsers cannot schedule a notification for later, so the website registers its push subscription with a small [Cloudflare Worker](push-server/src/index.js). Every minute the Worker looks for reminders that are due and sends a message from the selected source over Web Push.

| Part | File |
| --- | --- |
| Worker (HTTP API + every-minute cron) | `push-server/src/index.js` |
| Choosing a message from the selected source | `push-server/src/quotes.js` |
| Web Push encryption + VAPID signing | `push-server/src/webpush.js` |
| Time-zone / daylight-saving maths | `push-server/src/time.js` |
| Database table | `push-server/schema.sql` |
| Messages sent in notifications | `push-server/src/quotes.json` (generated, see below) |
| Browser side | `web/push_sw.js`, `web/history_db.js`, `lib/services/web_push/` |

Databases created before the spiritual-source preference existed may need the migration: `npm run db:migrate`.

### First-time deploy

```bash
cd push-server
npm install
npx wrangler login
npx wrangler d1 create divine-quotes-push       # copy database_id into wrangler.toml
npm run db:init                                 # create the table
npm run vapid                                   # only if .vapid-private.json doesn't exist yet
npx wrangler secret put VAPID_PRIVATE_KEY < .vapid-private.json
npm run deploy
```

Keep `.vapid-private.json` safe and out of git. Generating new keys means every visitor has to turn reminders off and on again.

### After editing messages

```bash
dart run tool/export_quotes.dart   # refresh push-server/src/quotes.json
cd push-server && npm run deploy
```

### Testing locally

```bash
cd push-server
npm test
npm run db:init:local
npx wrangler dev --test-scheduled --port 8787 --ip 127.0.0.1
node scripts/fake-push-service.mjs                  # in another terminal
curl "http://127.0.0.1:8787/__scheduled?cron=*+*+*+*+*"
```

---

## Publishing the website on GitHub Pages

`.github/workflows/deploy-web.yml` builds the Flutter web app and deploys it on every push to `main` (repository **Settings → Pages → Source: GitHub Actions**).

---

## Project structure

```
lib/
├── main.dart                         # App entry, first-run welcome
├── app_scope.dart                    # Gives screens the stores and services
├── theme.dart                        # Theme palette (light + dark), fonts
├── models/quote.dart                 # Quote + ScriptureSource
├── models/faith.dart                 # Christian, Hindu, Muslim, Sikh, none
├── data/quotes.dart                  # Starter content, daily pick, reflection prompts
├── services/
│   ├── settings_store.dart           # Reminder settings, welcome seen
│   ├── library_store.dart            # Name, saved, reflections, history (on device)
│   ├── notification_service.dart     # Daily messages (mobile + web) and history
│   ├── reminder_types.dart
│   └── web_push/                     # Web Push client (web) + stub (mobile)
├── screens/
│   ├── welcome_screen.dart
│   ├── faith_screen.dart             # Spiritual preference + Profile picker
│   ├── app_shell.dart                # Phone tabs + side menu, desktop top bar
│   ├── home_tab.dart                 # Daily message card (phone)
│   ├── desktop_home.dart              # Home page of the desktop website
│   ├── history_tab.dart               # Received / Saved
│   ├── profile_tab.dart               # Name, counts, settings
│   └── message_screen.dart            # Full message + reflection
└── widgets/
    ├── common.dart                    # Header, cards, buttons, sharing
    ├── illustrations.dart             # Drawn illustrations
    ├── reflection_box.dart            # Reflection prompt + note
    └── reminder_sheet.dart            # Time + source picker, iPhone help
web/
├── push_sw.js                         # Service worker: push, notification taps, offline
└── history_db.js                      # Received-message history (IndexedDB)
push-server/                            # Cloudflare Worker for web reminders
tool/export_quotes.dart                 # Exports content to the push server
tool/render_icon_test.dart              # Draws the app icon
test/                                   # Flutter tests
```

---

## Development principles

1. **Build on the existing foundation:** preserve working flows and improve incrementally.
2. **Separate content from presentation:** keep affirmations, source references, themes and prompts in maintainable data models.
3. **Ship in vertical slices:** implement one complete user journey at a time, with tests.
4. **Privacy by default:** collect the minimum data needed and explain any server-side processing.
5. **Measure usefulness, not screen time:** success means a meaningful, user-controlled practice.

## Suggested delivery sequence

1. **Foundation audit:** map existing screens, data models, notification flows and tests against this scope.
2. **Affirmation model and library:** introduce themes, original affirmation text, source references and browsing.
3. **Personalisation:** add user-selected themes, display preferences and reminder controls.
4. **Daily practice:** refine the affirmation detail, favourites, reflection and history journey.
5. **Atmosphere:** add optional backgrounds and audio with accessibility and performance controls.
6. **Widgets and polish:** implement platform-supported widgets, responsive QA and release readiness.

---

## Privacy

The current app stores personal settings, saved messages, reflections and history locally on the device. The web push server needs a browser push address, reminder time, time zone and selected source to deliver reminders.

Do not commit credentials, signing keys, private VAPID keys, personal notes or real user data. Review the privacy model again before introducing accounts, analytics, cloud sync or any new third-party service.
