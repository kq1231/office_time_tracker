# Office Time Tracker

Clock in, clock out, and see whether you're ahead or behind on your hours.

The app expects 9 hours on each day you work. Extra time on one day makes up for a short one, and the balance shows where you stand overall. It updates live while you're clocked in.

- **Several sessions a day,** including ones that run past midnight.
- **Forgot to clock in?** Add or edit a session by hand.
- **Reminders** 10 minutes before you reach 9 hours, 5 minutes before, and when you get there.
- **History** of every day.

Everything stays on your phone, in an [ObjectBox](https://objectbox.io/) database.

## Run it

```bash
flutter pub get
flutter run
```

## How it's built

Flutter and Riverpod. The balance updates every second without reading the database every second: the app loads the total once, then adds the time since. See `time_tracking_provider.dart`.
