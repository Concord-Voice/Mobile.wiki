Welcome to the Concord Voice Mobile wiki!

The mobile app brings Concord Voice to iOS and Android. It is in early development and is not in the App Store or Google Play yet.
iOS comes first, and Android follows.

## What works today (iOS)

* Sign-in, including code-based multi-factor authentication.
* Face ID or Touch ID to unlock your saved session on the next launch.
* Direct messages in existing conversations. Your phone encrypts each message before it leaves, and decrypts new ones as they arrive.

On iOS, the encryption runs in native code and private keys stay in the Keychain. The JavaScript side only holds handles to them.

## Not built yet

* Servers, channels, and alerts.
* Voice and video.
* Starting a new DM, older message pages, edits, reactions, and attachments.
* Passkey (WebAuthn) sign-in.
* Push notifications.
* The Android encryption module. Until it lands, Android cannot open encrypted messages.

## Supported versions

| Platform | Minimum | Tested on |
| --- | --- | --- |
| iOS | 16.0, best effort | Simulators from iOS 17.5 up |
| Android | API 26 (Android 8.0) | API 36 emulator |

"Best effort" means the app should run there, but nobody has tested it there. Your mileage may vary.

## Guides

* **[Building from source](https://github.com/Concord-Voice/Mobile/wiki/Building-from-Source)** - Run the app in a simulator or on your own device.

Looking for the desktop app? See the [Desktop wiki](https://github.com/Concord-Voice/Desktop/wiki).
