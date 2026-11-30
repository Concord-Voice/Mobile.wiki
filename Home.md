Welcome to the Concord Voice Mobile wiki!

You can build the iOS or Android app, sign in to your server, and reply to an existing direct message. Both apps encrypt the text on your phone. If someone sends you a photo, video, or document, you can open it there too.

## What you can use

| Feature | What you see |
| --- | --- |
| Sign-in | Use your server address, email, password, and a code if your account requires one. A supported phone can remember the session behind biometrics. |
| Messages | Read the newest page of an existing conversation. New messages appear while it stays open. Send a text reply from the composer. |
| Files and GIFs | View incoming attachments. Animated content follows your settings. Share or save a decrypted copy when you choose. |
| You | Log out and clear the app's saved session. |

**Servers** and **Alerts** show “Coming next.” Mobile has no calling screen, push notifications, passkey sign-in, or attachment upload. Start a new DM from another Concord client first. Then open **Messages** on the phone.

## Guides

* [Building from source](https://github.com/Concord-Voice/Mobile/wiki/Building-from-Source) covers local installation and the server connection.
* [How it works](https://github.com/Concord-Voice/Mobile/wiki/How-it-works) follows the session, the device keys, and a message.
* [Messages and attachments](https://github.com/Concord-Voice/Mobile/wiki/Messages-and-attachments) covers previews, sharing, and what to do when a conversation disconnects.

## Supported versions

| Platform | Build minimum | Runtime coverage |
| --- | --- | --- |
| iOS | 16.0, best effort | Historical simulator tests start at 17.5. Each native run names its simulator version. |
| Android | API 26 (Android 8.0) | The native workflow uses an API 36 emulator. |

The minimum tells you what the app targets. For a particular build, check the runtime recorded in its [native validation run](https://github.com/Concord-Voice/Mobile/actions/workflows/mobile-native.yml).

Looking for the desktop app? See the [Desktop wiki](https://github.com/Concord-Voice/Desktop/wiki).
