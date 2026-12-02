# Insulin Log Buddy

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Room](https://img.shields.io/badge/Room-SQLite-0B57D0?style=flat-square&logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-optional-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

**A local-first Android companion for logging insulin, glucose, and carbs.**

I built this for my son, who lives with Type 1 diabetes, as a CIS165DA mobile app project.

> **Disclaimer:** Insulin Log Buddy is a personal logging tool. It is not medical advice, not a medical device, and not a substitute for care from a qualified clinician. Always follow your care team's guidance for dosing and treatment decisions.

This public repository hosts the product website, privacy page, and screenshots. The Android/Java source lives in a private repo while the app is still in active development.

**Live site:** [positivephill.github.io/insulinlogbuddy](https://positivephill.github.io/insulinlogbuddy/)

---

## Screenshots

| Dashboard | Calendar | Glucose trends |
|:---:|:---:|:---:|
| <img src="screenshots/dashboard.png" width="220" alt="Dashboard with empty state and Add Dose button" /> | <img src="screenshots/calendar.png" width="220" alt="Calendar history with a selected day and dose details" /> | <img src="screenshots/graph.png" width="220" alt="Recent glucose history graph with high and low markers" /> |

| PDF report | Share sheet | Settings |
|:---:|:---:|:---:|
| <img src="screenshots/pdf_report.png" width="220" alt="Insulin Log Report PDF with table, summary, and graph" /> | <img src="screenshots/share.png" width="220" alt="Android share sheet for InsulinLog_Report.pdf" /> | <img src="screenshots/settings.png" width="220" alt="Settings with reminders and cloud sync options" /> |

| Double Dice | High / Low | Bug Bash |
|:---:|:---:|:---:|
| <img src="screenshots/dice.png" width="220" alt="Double Dice mini-game" /> | <img src="screenshots/cards.png" width="220" alt="High Low cards mini-game" /> | <img src="screenshots/snake.png" width="220" alt="Bug Bash mini-game" /> |

<img src="screenshots/about_privacy.png" width="280" alt="In-app privacy and about screen" />

---

## What it does

Insulin Log Buddy is a native Android app for day-to-day diabetes logging. You record insulin doses, glucose readings, carbs, and notes on your phone. The home screen shows today's totals, the latest glucose reading, and a credit balance earned by logging. Optional Firebase sign-in unlocks cloud backup and restore. Small mini-games give a short break without leaving the app.

---

## Features

- **Dose logging:** Add and edit Bolus or Long-acting insulin, units, glucose, carbs, notes, date, and time. Swipe to delete from the home list.
- **Smart unit prefill:** Suggests units from the most recent matching dose type (Bolus within about 6 hours, Long-acting within about 36 hours).
- **Dashboard:** Today's insulin total, last logged glucose (color-coded), and game credits.
- **Calendar history:** Month view with colored day dots based on glucose (green / amber / red). Tap a day to read that day's entries.
- **Glucose trends:** Custom line chart of recent readings with High (180) and Low (70) guides and color-coded points.
- **PDF export:** Pick a date range, generate `InsulinLog_Report.pdf` (table, totals, average glucose, chart), then share through the system share sheet.
- **Daily reminder:** Optional 8:00 PM notification to log.
- **Settings:** Name and contact email for reports, mute sounds, factory reset of local data, sign out.
- **Optional cloud sync (beta):** Firebase Auth email/password; backup and restore of doses and settings via Firestore when signed in.
- **Credits and mini-games:** New doses award credits. Games include Double Dice, High / Low cards, Bug Bash, and Void Crawler (the last two open from the in-app info page).

---

## Tech stack

| Area | Choice |
| --- | --- |
| Language | Java 11 |
| Platform | Android (minSdk 24, target/compileSdk 36) |
| UI | Material Components, View Binding, tablet layouts (`sw600dp`) |
| Local data | Android Room (SQLite), SharedPreferences, on-device JSON for game stats |
| Background work | `ExecutorService` for Room and PDF work |
| Cloud (optional) | Firebase Auth, Firestore; Crashlytics and Analytics are wired in the app module |
| Other | Material CalendarView, custom `GlucoseGraphView`, `PdfDocument` + FileProvider, BillingClient scaffold |

Build tooling verified in the private app project: Android Gradle Plugin 8.13.1, Gradle 8.13 wrapper.

---

## How to build and run

### This website repo

```bash
git clone https://github.com/PositivePhill/insulinlogbuddy.git
cd insulinlogbuddy
```

Open `index.html` in a browser, or use any static host. The published site is already on [GitHub Pages](https://positivephill.github.io/insulinlogbuddy/).

### Android app (private source)

Source is not published here. With a clone of the private Android project:

1. Install [Android Studio](https://developer.android.com/studio) (recent stable) with an Android SDK that includes API 36.
2. Use JDK 11 or newer (the project compiles with Java 11).
3. Open the project root (the folder that contains `settings.gradle.kts` and the `app` module).
4. Add a valid `app/google-services.json` from your Firebase project. That file is gitignored and required for Auth, Firestore, and related plugins.
5. Let Gradle sync (wrapper uses Gradle 8.13).
6. Run the `app` configuration on an emulator or device on API 24+.

Release builds are not minified yet (`isMinifyEnabled = false`). Play Billing is scaffolded for a future premium upgrade and is not a required step to run a debug build.

---

## Project structure

**This repository**

```text
insulinlogbuddy/
├── index.html          # Product landing page
├── privacy.html        # Public privacy page
├── screenshots/        # App screenshots used above
├── LICENSE             # MIT
└── README.md
```

**Android app (private), high level**

```text
app/src/main/java/com/example/insulinlogbuddy/
├── MainActivity, AddEditDoseActivity, ...   # Screens
├── Dose, DoseDao, DoseDatabase              # Room model and access
├── GlucoseGraphView, PdfExportManager       # Charts and PDF
├── SettingsActivity, SignInActivity         # Prefs, Auth, backup/restore
├── GameActivity, GameHighLowActivity, ...   # Mini-games
└── ReminderReceiver, BillingManager, ...
app/src/main/assets/                         # info/privacy HTML, Bug Bash, Void Crawler
```

---

## Privacy and data

<img src="screenshots/about_privacy.png" width="260" alt="Privacy screen" />

- **Default storage is on-device.** Dose history lives in a Room database (`dose_database`). Preferences and credit balance use SharedPreferences (`UserPrefs`). Game stats can also be saved as JSON in the app's private files directory.
- **Cloud is optional.** If you sign in, Firebase Auth identifies the account and Firestore can store doses under `users/{uid}/doses` plus settings fields. Backup and restore are user-triggered from Settings (labeled Cloud Sync (Beta)).
- **No ads.** There is no ad SDK in the project. Firebase Analytics and Crashlytics are included in the app dependencies for optional diagnostics.
- **Exports you start.** PDF reports are written under the app's external files directory and shared only when you choose a share target.
- **Reset.** Settings can wipe local logs and preferences. Uninstalling the app removes on-device app data.

See [privacy.html](privacy.html) for the public privacy page.

---

## Roadmap

Honest next steps, not promises:

- Keep polishing logging and PDF reports for real clinic visits
- Harden optional cloud backup/restore beyond the current beta path
- Finish or clearly gate the Play Billing premium path
- Prepare a public Play Store listing when the app is ready to share more widely
- Consider opening more of the Android source when that makes sense for the project

---

## Author

**Phillip Mattern** ([PositivePhill](https://github.com/PositivePhill))  
CS student · founder of [Possum Mattern Studios](https://www.possummatternstudios.com)

Portfolio: [positivephill.github.io/portfolio](https://positivephill.github.io/portfolio/)

Built as coursework for CIS165DA (Mobile App Development), and still maintained as a personal project.

---

MIT License. See [LICENSE](LICENSE).
