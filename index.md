---
layout: default
title: LazySwipe Privacy Policy
---

# LazySwipe Privacy Policy

- **Effective date:** 30 November 2026
- **App:** LazySwipe (Android, package name `com.lazyswipe.app`)
- **Developer:** Art Emmanuel Ilustrisimo
- **Contact:** ilustrisimoart16@gmail.com

LazySwipe lets you turn pages in reading apps (manga, manhua, light novels and similar) with your
voice. You say the wake word "Swiper", then a direction such as "right", and LazySwipe sends a swipe to the
reading app that is open.

This policy explains, in plain language, what LazySwipe accesses on your phone, why, and what
happens to it.

## The short version

- LazySwipe does all speech recognition **on your phone**. Your voice is never recorded to a file,
  never stored, and never sent anywhere.
- LazySwipe has **no accounts, no analytics, no ads, no crash reporting and no tracking**. It
  contains no third-party code that collects data.
- LazySwipe does **not sell, share or transfer** any of your information to anyone. The developer
  never receives any data from the app.
- LazySwipe **never connects to the internet**. It does not even have Android's internet
  permission. The voice-recognition model is built into the app.
- Your settings are kept on your phone. If you have Android's backup to your Google account
  turned on, Android may include them in that backup (see "Backups" below).

## 1. Microphone

**What LazySwipe does:** While the voice listener is running, LazySwipe keeps the microphone open so it
can hear its trigger words. Android shows a persistent "LazySwipe is listening" notification and,
on newer Android versions, the system microphone indicator whenever this is happening.

**How your audio is handled:**

- Sound from the microphone is read in short pieces (about 50 milliseconds at a time) straight
  into the phone's memory and handed to **Vosk**, an open-source speech-recognition engine that
  runs entirely on your phone.
- Vosk is set to listen only for LazySwipe's short list of command words (for example the wake word "Swiper",
  "right", "left", "up", "down", "pause", "start", "end", and any single-word phrases you add).
- Each piece of audio is discarded as soon as it has been processed. **LazySwipe never saves audio
  to a file, never keeps a recording, and cannot send audio anywhere** — it has no internet access.
- When a command word is recognised, LazySwipe performs the matching action (such as a swipe) and
  keeps nothing else.

**How to stop it:** Say "Swiper pause" to stop reacting to commands, or "Swiper end" to stop the
listener completely (the microphone is then released). You can also stop it from inside the app,
or remove the microphone permission in Android Settings at any time.

## 2. Accessibility service

LazySwipe uses Android's **Accessibility service**. This is the only way Android allows one app to
perform a swipe on another app's screen, which is LazySwipe's core purpose. LazySwipe is not an
accessibility tool for a specific disability; it uses this service to turn pages hands-free.

**What the accessibility service does:**

- It performs swipe gestures on your screen when you speak a command.
- If a reading app blocks a swipe (for example, a loading overlay is on top), LazySwipe tries a
  "scroll" action on the reading content instead, so the page still turns.

**What the accessibility service reads:**

- **The name of the app currently in the foreground** (its package name, such as
  `com.example.reader`). LazySwipe checks this at the moment it is about to send a swipe, to make
  sure the app on screen is one of the reading apps you chose. If it is not, or it can't tell,
  no swipe is sent.
- **The layout of the current screen, only when a swipe is blocked.** In that case LazySwipe looks
  through the structure of the on-screen elements to find the first one that can scroll (the
  reading area) and asks it to scroll. LazySwipe only checks whether each element can scroll; it
  does not read, copy or keep the text, images or other content shown on your screen.

LazySwipe asks Android to send it accessibility events **only from the reading apps you have
chosen**, so it does not receive events from any other app, such as your banking, messaging or
email apps. Choosing at least one reading app is required, and LazySwipe never swipes in an app
you have not chosen.

**None of this information is stored or sent anywhere.** The app name is checked in the phone's
memory when a swipe is about to be sent and is not kept afterwards.

The accessibility service stays switched on until you turn it off. You can turn it off at any
time in **Settings → Accessibility → LazySwipe** (the exact location varies by phone maker; it may be
under "Installed apps" or "Downloaded apps").

## 3. List of apps on your phone

LazySwipe only works in the reading apps you choose. To let you choose, the **reading apps**
screen shows the apps on your phone that have a home-screen icon, with their names and icons.

- This list is read **only while the reading-apps screen is open**, and only to display it to
  you.
- It is not stored, and it is never sent anywhere.
- Only the apps **you tick** are saved, as their package names, on your phone (see section 5).

LazySwipe does not request Android's "see all installed apps" permission (`QUERY_ALL_PACKAGES`).

## 4. No internet connection

LazySwipe does not connect to the internet at all, and it does not request Android's internet
permission. Everything it needs, including the speech-recognition model (Vosk's small English
model), is included in the app you install from Google Play. Nothing about you, your voice, your
screen or your use of the app can be sent anywhere by LazySwipe.

## 5. What LazySwipe stores on your phone

LazySwipe saves a small amount of settings in the app's private storage on your phone (using
Android's DataStore). Other apps cannot read it. It contains:

- your **voice phrases** and which action each one performs;
- your **calibration settings** (swipe distance, swipe speed, and how long LazySwipe waits for a
  command after hearing the wake word "Swiper");
- your **reading-apps list** (the package names of the apps you ticked);
- the **position of the floating indicator dot** and whether it is shown.

LazySwipe also keeps a copy of its **voice-recognition model**, which comes built into the app and
is unpacked into its private storage the first time the listener starts. The model is the same
for every user and contains nothing about you.

LazySwipe does not store audio, transcripts of what you say, screen content, or a history of the
apps you use.

### Backups

Android can automatically back up app settings to your Google account ("Backup by Google One" /
"Back up to Google Drive", depending on your phone), and can copy app data when you move to a new
phone. LazySwipe allows this so your phrases and settings can be restored on a new device.

- If backup is turned on in your phone's settings, **Android** (not LazySwipe) may copy the settings
  listed above to your Google account, under Google's privacy policy. The developer of LazySwipe
  cannot see or access these backups.
- The voice-recognition model is **excluded** from cloud backups (it is unpacked again from the
  app instead).
  It may be copied during a direct phone-to-phone transfer.
- You control this in your phone's settings, usually **Settings → System → Backup** or
  **Settings → Google → Backup** (this varies by phone maker).

## 6. Other permissions and what they are for

- **Display over other apps** (`SYSTEM_ALERT_WINDOW`): shows the small floating dot above your
  reading app so you can see at a glance whether LazySwipe is listening, waiting for a command, or
  paused. It shows only a coloured dot and reads nothing from the screen.
- **Notifications** (`POST_NOTIFICATIONS`) and **foreground service**
  (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MICROPHONE`): Android requires an app that keeps
  the microphone open in the background to show a persistent notification. LazySwipe's notification
  shows the listener's status (for example "Listening" or "Paused"). LazySwipe sends no other
  notifications.
- **Battery optimisation exemption** (optional): LazySwipe's setup screen opens Android's battery
  settings, where *you* can choose to stop Android from putting LazySwipe to sleep, so the voice
  listener keeps working while you read. LazySwipe does not request a special permission for
  this, and it gives LazySwipe no access to any data.

## 7. What LazySwipe does not do

- No user accounts or sign-in.
- No analytics, usage statistics, advertising, advertising IDs or tracking.
- No internet access, so no crash reports, diagnostics or anything else sent anywhere.
- No third-party software development kits (SDKs) that collect data. The only third-party
  components are open-source libraries that run locally: Vosk (speech recognition), and
  Google's Android Jetpack libraries (user interface, settings storage).
- No selling, renting, sharing or transferring of your information. Because LazySwipe never sends
  any information to the developer, there is nothing to share.
- No access to your contacts, location, photos, files, camera or messages.

## 8. Children

LazySwipe is not directed at children under 13 (or the equivalent minimum age in your country), and
it does not knowingly collect personal information from anyone, including children. Because the
app sends no personal information off the device, the developer has no information from
children to delete. If you have a question about this, contact us at the address below.

## 9. Deleting your data

Everything LazySwipe keeps is on your phone. You can remove it at any time:

- **Clear LazySwipe's data:** Settings → Apps → LazySwipe → Storage → **Clear storage** (or "Clear
  data"). This deletes your phrases, settings, reading-apps list and the unpacked voice model. The model
  is unpacked again from the app next time you start the listener.
- **Uninstall LazySwipe:** this removes the app and everything it stored on the phone.
- **Backups:** to remove a copy that Android backed up to your Google account, manage or delete
  it in your phone's backup settings or your Google account (Google Drive → Backups).

Because the developer never receives your data, there is nothing held by the developer to
delete.

## 10. Changes to this policy

If LazySwipe's handling of information changes, this policy will be updated and the new effective
date shown at the top. Significant changes will also be noted in the app's release notes on
Google Play. Please check this page from time to time.

## 11. Contact

If you have any questions about this policy or about LazySwipe's privacy practices, contact:

**Art Emmanuel Ilustrisimo**
Email: **ilustrisimoart16@gmail.com**
