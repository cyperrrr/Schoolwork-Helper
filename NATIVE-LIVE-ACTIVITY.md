# Dynamic Island / Live Activities: what is possible

A website or home-screen web app (PWA) **cannot** create a real iOS Live Activity or Dynamic Island. Apple only allows that from a native app using ActivityKit. This app does not fake one.

## What the web app does today
- Header countdown: "Starts in 14:32" in the last 15 minutes, then time elapsed / time left during the session, then "Session done".
- In-app and browser notifications (only while the app is open): "School starts in N minutes", "Schoolwork Time", "Session complete: N lessons done".
- Every date and countdown comes from the phone's own clock and time zone.

## Works without any native app (free)
iPhone **Shortcuts → Automation → Time of Day**, Mon-Fri at 11:50 and 12:00: "Show Notification" ("School starts in 10 minutes") and "Open URL" (your app address). This fires even when the app is closed. A recurring Calendar event with alerts also works.

## What a real Live Activity needs
1. A native iOS app (Swift/SwiftUI, Xcode) with a Widget Extension using ActivityKit, and `NSSupportsLiveActivities = YES`.
2. An Apple Developer Program account (paid) to run it on your iPhone long-term and to get push keys.
3. A small server (for example a Cloudflare Worker with a cron trigger) that sends ActivityKit pushes through APNs: start at 11:50 (push-to-start needs iOS 17.2+), update at 12:00, end at 2:00 PM.
4. A way to share data: the app exports `{ "session": {"start":"12:00","end":"14:00","days":[1,2,3,4,5]}, "overrides": {"2026-12-23":"off"}, "today": {"assigned": 7, "done": 3} }` (matches the Settings → Data backup) so the native app and server know the schedule.

The web app already keeps schedule, days off and progress in one JSON document, so a native companion can read it without changing the web app's design.
