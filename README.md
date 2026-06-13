# Waterfall

**A hydration tracker for Android — tracks intake across drink types, builds streaks, and reminds you to drink throughout the day.**

[![Download Latest APK](https://img.shields.io/github/v/release/rajwalgautam/water-tracker-release?label=Download%20Latest%20APK&style=for-the-badge&logo=android&color=2196F3)](https://github.com/rajwalgautam/water-tracker-release/releases/latest)

> This repository hosts the APK releases for Waterfall. Every new release created in the source repository automatically builds and publishes a new APK here.

<p align="center">
  <img src="screenshots/today.png" alt="Today screen" width="300"/>
  &nbsp;&nbsp;&nbsp;
  <img src="screenshots/calendar.png" alt="Calendar screen" width="300"/>
</p>

---

## Features

- **Personalized daily goal** — calculated from your weight and activity level (sedentary / light / active / heavy), or set manually
- **12 drink types** with individual hydration effectiveness ratings (Water 100%, Tea 90%, Coffee 80%, Soda 70%, Beer 25%, Wine −50%, etc.) — ratings are fully customizable in Settings; negative percentages model dehydrating drinks
- **Reorderable drink carousel** — drag drinks into the order you use most; recently-used amounts are saved per drink
- **Four streak types** — Goal / Almost-there / Hydrated / Sip streaks; pick which one appears on Today, and the calendar shows all four
- **Streak notifications** — toasts when a streak ticks up, plus daily end-of-day summaries (optional)
- **Monthly calendar** — color-coded day tiles (green / amber / red) showing your history at a glance; tap any past day to view or edit its entries
- **Analytics tab** — view your intake trends over a custom period (Week, Month, Year, or All time) with a bar chart, completion rate, best day, and drink-type breakdown
- **Celebration** — confetti animation and haptic feedback when you first hit your daily goal
- **Hydration reminders** — repeating notifications every 1, 2, 3, or 4 hours; reminders automatically resume after a device restart
- **Built-in updates** — the app checks for new versions on launch and lets you download and install them in one tap
- **Private profile** — your weight and activity level are hidden until you expand the profile card in Settings
- **Backup & restore** — export your logs and settings as JSON and import them again
- **ml / oz and lb / kg** — full unit toggle throughout the app
- **Editable history** — add or delete entries for today or any past date

---

## Requirements

- Android 8.0 (Oreo, API 26) or higher
- ~100 MB of free storage

---

## Installation

Because Waterfall is distributed as a sideloaded APK rather than through the Play Store, Android will prompt you to allow installation from unknown sources. This is normal and safe — you are installing directly from this repository.

1. **Download the APK** — tap the badge above, or go to [Releases](https://github.com/rajwalgautam/water-tracker-release/releases/latest) and tap the `.apk` file.

2. **Allow installation from this source** — when prompted by Android, tap **Settings**, enable **Install unknown apps** for your browser or Files app, then go back and tap **Install**.
   - On older Android versions (8–9) this setting is under **Settings → Security → Unknown sources**.

3. **Install** — tap **Install** on the confirmation screen. The app will appear in your launcher as **Waterfall**.

4. **Open and set up** — complete the short onboarding flow (name → weight → activity level) and your daily goal is calculated automatically.

---

## Permissions

Waterfall requests the following permissions. None of them access personal data or the internet.

| Permission | Why it's needed |
|---|---|
| `RECEIVE_BOOT_COMPLETED` | Restores scheduled reminders after the device restarts |
| `SCHEDULE_EXACT_ALARM` | Fires hydration reminders at precise times |
| `VIBRATE` | Produces haptic feedback on interactions and goal achievement |

---

## Release Notes

Each release includes auto-generated notes summarising the changes merged since the previous build. You can read them on the [Releases page](https://github.com/rajwalgautam/water-tracker-release/releases).

---

## About

Waterfall is built with [Expo](https://expo.dev) 55 / React Native 0.83 and compiled via GitHub Actions on every push to `main`.
