# DAYMARK

### Make today count.

A personal productivity and finance management Android app built to bring tasks, reminders, and everyday finances together in one place.

Designed with a minimal interface, local data storage, and an offline-first approach.

## Overview

Daymark is designed to simplify everyday organisation without relying on multiple applications.

It combines task planning, recurring schedules, intelligent reminders, and personal expense tracking in a single Android application.

**Core principles**

- Minimal and distraction-free interface.
- Reliable local data persistence.
- Practical task and reminder management.
- Simple personal finance tracking.
- User-controlled appearance and preferences.

## Features

### Task Management

- Create, edit, and organise tasks.
- Set priorities, categories, notes, and schedules.
- Support one-time and recurring tasks.
- Daily, weekly, and custom recurrence.
- Dedicated Inbox, Today, Upcoming, Overdue, and Completed views.

### Reminders

- Schedule notifications for tasks.
- Snooze or postpone reminders.
- Mark tasks complete directly from notifications.
- Dismiss reminders without completing tasks.
- Restore scheduled reminders after device reboot.

### Personal Finance

- Record income and expenses.
- Categorise transactions.
- Track monthly income, spending, and savings.
- Set monthly budgets.
- Analyse category-wise spending and financial trends.

### Personalisation

- Dark, light, and system themes.
- Clean Material Design 3 interface.
- INR currency formatting.

## Technology Stack

| Technology        | Implementation                 |
| ----------------- | ------------------------------ |
| Kotlin            | Application development        |
| Jetpack Compose   | UI development                 |
| Material 3        | Design system                  |
| Room              | Local database                 |
| Coroutines & Flow | Asynchronous and reactive data |
| AlarmManager      | Reminder scheduling            |
| BroadcastReceiver | Notification actions           |
| SharedPreferences | Theme preferences              |

## Architecture

```text
                 DAYMARK
                    |
             Jetpack Compose
                    |
             Application Layer
                    |
          -----------------------
          |          |          |
         Tasks     Finance    Settings
          |          |          |
          -----------------------
                    |
               Room Database
                    |
             Local Persistence
```

**Reminder workflow**

```text
Task → AlarmManager → Notification
                           |
              -----------------------
              |       |       |     |
           Complete Snooze  Later Dismiss
              |       |       |     |
              -----------------------
                           |
                  Database Update
```

## Privacy & Storage

Daymark follows a local-first approach.

- Data is stored locally using Room.
- No account registration is required.
- No external backend is required for core features.
- No cloud synchronisation is implemented.

## Getting Started

**Prerequisites**

- Android Studio
- Android SDK 37
- Android 8.0 (API 26) or higher

**Setup**

```bash
git clone https://github.com/YOUR-USERNAME/Daymark.git
```

1. Open the project in Android Studio.
2. Allow Gradle to sync.
3. Connect an Android device or start an emulator.
4. Build and run the application.

## Project Status

**Active Development**

Daymark is an independently developed personal Android application. Features and implementation are subject to ongoing refinement, particularly around reminder reliability, recurring schedules, and financial insights.

## Developer

**Independently designed and developed.**

*DAYMARK — Make today count.*
