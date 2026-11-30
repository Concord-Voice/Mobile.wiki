Welcome to the Concord Voice Mobile wiki!

You can build the iOS or Android app, sign in to your server, and reply to an existing direct message. Both apps encrypt the text on your phone. If someone sends you a photo, video, or document, you can open it there too.

## Where do I start?

| I want to… | Use this guide |
| --- | --- |
| Install my own build | [Building from source](https://github.com/Concord-Voice/Mobile/wiki/Building-from-Source) takes you through the iOS or Android setup. |
| Connect to my server for the first time | [Sign-in and saved sessions](https://github.com/Concord-Voice/Mobile/wiki/Sign-in-and-saved-sessions) covers the server field, codes, biometrics, and logout. |
| Open a conversation and reply | [Messages and attachments](https://github.com/Concord-Voice/Mobile/wiki/Messages-and-attachments) walks through the list, composer, previews, sharing, and saving. |
| Find Settings or stop GIFs playing | [Settings and accessibility](https://github.com/Concord-Voice/Mobile/wiki/Settings-and-accessibility) identifies the mobile, account, and phone controls. |
| Get back into my account | [Account access and recovery](https://github.com/Concord-Voice/Mobile/wiki/Account-access-and-recovery) explains the options for a changed phone, missing password, or lost second factor. |
| Diagnose a failure | [Connection and sign-in errors](https://github.com/Concord-Voice/Mobile/wiki/Connection-and-sign-in-errors) starts with what you saw on the screen. |
| Understand or test the implementation | [How it works](https://github.com/Concord-Voice/Mobile/wiki/How-it-works) traces the request. [Check a mobile build](https://github.com/Concord-Voice/Mobile/wiki/Check-a-mobile-build) tells you what each test can prove. |

## Your first minute after sign-in

**Messages** opens first. Tap an existing conversation to read and reply. The number beside a conversation is its unread count. An empty list shows “No conversations yet.” Start a DM from another Concord client. Reopen the list on your phone.

Tap **‹ Back** from the chat to see the bottom tabs again. **You** contains **Log out**. **Servers** and **Alerts** both show “Coming next.” Mobile has no channel or calling screen. The current mobile UI also lacks passkey sign-in, push notifications, a new-DM button, and attachment uploads.

## Supported versions

| Platform | Build minimum | Runtime coverage |
| --- | --- | --- |
| iOS | 16.0, best effort | Historical simulator tests start at 17.5. Each native run names its simulator version. |
| Android | API 26 (Android 8.0) | The native workflow uses an API 36 emulator. |

The minimum tells you what the app targets. For a particular build, check the runtime recorded in its [native validation run](https://github.com/Concord-Voice/Mobile/actions/workflows/mobile-native.yml).

Looking for the desktop app? See the [Desktop wiki](https://github.com/Concord-Voice/Desktop/wiki).

[Documentation and software notices](https://github.com/Concord-Voice/Mobile/blob/main/NOTICE.md)
