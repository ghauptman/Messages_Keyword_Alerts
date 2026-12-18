# Google Messages Keyword Alerts

Messages Keyword Alerts is an Android app that watches incoming Google Messages texts and sends a phone notification when a new message contains a keyword or phrase. It is the text-message companion to Gmail Keyword Alerts.

## Features
- Set up to three keywords or phrases, such as `delivered`, `out for delivery` and `ready for pickup`. Matching ignores upper and lower case.
- See which keyword matched in the notification title. If a message matches two saved terms, you get an alert for each one.
- Works for SMS, MMS and RCS (chat) messages in Google Messages.
- Alerts arrive as messages come in. There is no polling interval to set and no account, password or server.
- Tap an alert to open the conversation in Google Messages.
- Send test alert shows what an alert looks like.

## How it gets messages
The app uses two sources on the phone and never alerts twice for the same message:

| Source | Covers | Needs |
|---|---|---|
| Notification access | SMS, MMS and RCS chats | Google Messages notifications must not be fully turned off. Setting them to **Silent** is fine. |
| SMS access | Plain SMS only | Nothing else. Works even when Google Messages notifications are fully off. |

If you only care about SMS (most delivery and pickup texts are SMS), you can turn Google Messages notifications off completely. For RCS chats, set Google Messages notifications to Silent instead of off.

Messages that arrived before you tap Start alerts are ignored, and so are messages sent more than 7 days ago, even if they only reach the phone now (for example after the phone was off or RCS chats re-sync).

## Requirements
- Android 8.0 or later.
- Google Messages.
- Notification access and SMS permission for Messages Keyword Alerts, plus permission to post notifications.

## Install and set up
1. Download the v1.1 Android APK, `Messages-Keyword-Alerts.apk`, from this repository and open it on your phone. If Android prompts you, allow installs from the app you used to open the file. Play Protect may warn about an app from outside the Play Store; choose to install anyway.
2. Open Messages Keyword Alerts and enter at least one keyword or phrase. Leave unused fields blank.
3. Tap **Start alerts**. Allow SMS and notifications when asked.
4. On the Notification access screen, turn on **Messages Keyword Alerts**.
5. Back in the app, check that the status says **Watching Google Messages**.

### If Android says a setting is restricted
Android 13 and later block notification access (and on newer versions, SMS access) for apps installed from an APK file until you allow it:
1. Tap **App info** in the app (or Settings > Apps > Messages Keyword Alerts).
2. Tap the **⋮** menu at the top right, then **Allow restricted settings**, and confirm.
3. Return to the app and tap **Allow notification access** or **Allow SMS access** again.

## Test it
Ask someone to text you a message containing one of your keywords, or send one to yourself. You should get an alert titled `Keyword: <your keyword>` within a second or two.

## Troubleshooting
| What you see | What to check |
|---|---|
| "Watching SMS only" | Notification access is off. Tap Allow notification access, and see the restricted-settings steps above if it is greyed out. |
| No alert for an RCS chat | Google Messages notifications must be on or Silent, not off. Also check the chat's own notification setting inside Google Messages. |
| No alert at all | Check that the status line is not "Alerts are off", app notifications are allowed, the message arrived after you tapped Start alerts, and it was sent within the last 7 days. |
| Alerts stop after a while | Some phones stop background apps. In Settings > Apps > Messages Keyword Alerts > Battery, choose Unrestricted. |

## Privacy
Everything stays on the phone. The app has no internet permission, reads only Google Messages notifications and incoming SMS, and stores only your keywords and a short list of recent message fingerprints used to avoid duplicate alerts. Stop alerts turns matching off; to remove access completely, turn off notification access and SMS permission in Android settings or uninstall the app.
