# SmartAlarm Android App (v5.0 — Polished UI + Alarms + Calendar + Drink Water + Timer/Stopwatch + Missed Alarms Log)

Complete offline Android alarm, calendar, hydration reminder, countdown timer/stopwatch, and tasks app built with **Kotlin, Jetpack Compose (Material 3), Room (with automatic v1->v2->v3 migrations), and AlarmManager**.

## What's New in v5.0
- **4-Tab Bottom Navigation + Seamless Edge-to-Edge Status Bar:** Spacious **Alarms**, **Water**, **Timer**, and **Tasks** tabs with filled/outlined state icons, plus dedicated **Calendar** and **Missed Alarms Bell Badge** icons in the top bar.
- **Adaptive Next-5 Carousel & Balanced 2x2 Dashboard:** Full-width single-alarm preview or 88%-width peeking carousel with live countdown badges (`In 2h 15m`), circular icon backdrops on **Today / Tomorrow / All / Missed**, and a 2-pill bar for **This Week** & **Skipped**.
- **Tabular Numerals (`tnum`) & Baseline-Locked Cards:** Zero digit jitter on all clocks, countdown timers, stopwatches, and water progress counters; 4dp left category color stripes; compact Skip Next pills; and delete confirmation protection.
- **Hero Time Picker & Grouped Editor Cards:** Quick `-` / `+` hour and minute steppers, full-width `AM | PM` segmented switch, and clean Material 3 cards for Schedule, Sound/Voice, and Snooze/Photo.
- **Frosted Control Dock on Ringing Screen:** High-contrast dark frosted container over uploaded ringing photos.

## Build the APK via GitHub Actions
1. Extract `SmartAlarm-Android-Project-v5.0.zip` and upload the files inside `SmartAlarm/` to your GitHub repository (`main` branch).
2. Open the **Actions** tab on GitHub and wait ~3–5 minutes for **Build SmartAlarm APK** to turn green.
3. Download **SmartAlarm-debug-apk** under **Artifacts**, extract `app-debug.apk`, and install it over your existing app (all existing alarms, water logs, and tasks remain preserved).
