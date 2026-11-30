Start with the last screen that worked. A phone that opens **Messages** has already passed the sign-in screen. A problem opening one chat needs a different check from a refusal at **Log in**.

## Before you reach Messages

| What the app says | What to check |
| --- | --- |
| `Enter a server address like https://chat.example.com.` | Enter the address for your server. Include the scheme and host. Omit any path, invite link, or query string. |
| “Could not reach the server. Check your connection.” | Check the phone's network connection and the server address. Confirm with the operator that the phone can reach that address. |
| “Wrong email, password or code.” | Check which server owns the account. Re-enter the credentials or the code for the selected two-step method. |
| “Too many attempts. Try again later.” | Wait before you retry. Repeated submissions can keep hitting the same limit. |
| “This server does not accept this app yet.” | Ask the operator whether that server accepts this mobile client. Include the platform and the action that failed. |
| “This version of the app is no longer supported. Update it to continue.” | Use a build the operator supports. This message can follow a minimum-version refusal or revoked app attestation. |
| “This build of the app has no secure encryption module, so it cannot sign in.” | If you built the app, verify the native module in that build. Restarting Metro alone does not add native code. |
| “This account uses an older key format the app cannot open yet.” | Use another client that supports the account. Mobile can open accounts that use Argon2id. |

A public server address needs HTTPS. The API client makes an HTTP exception for `localhost` and `127.0.0.1` during local development. A phone's loopback address points back at the phone. Use a reachable HTTPS address for a separate server.

## The list opens but the chat disconnects

1. Return to **Messages**.
2. Reopen the same conversation.
3. If the app reports that the server is busy, wait before you reopen it again.
4. After a failed send, inspect the composer. If the text returned, send it again when the conversation has reconnected.

The app loads history and subscribes when you open a conversation. It has no background reconnect loop. Switching between conversations during a server overload uses the same wait period. If you started a newer draft during a failed send, the app keeps the newer text.

For an operator, the useful distinction is HTTP versus WebSocket. Login and the list use the control-plane REST API. Each chat requests a ticket and opens a WebSocket under `/api/v1/ws`. Check the proxy route and whether the server allows the exact origin `app://concord-mobile`. The production Self-Hosted Compose configuration includes that origin. A custom allowlist must retain it.

## Only one message or attachment fails

A message whose key cannot load stays in the conversation. Reopening asks for the key again. A message that still cannot decrypt appears as an unreadable row. This distinguishes a problem with that message from a disconnected chat.

| File message | What to do |
| --- | --- |
| “Couldn't open. Tap to try again” | Tap the retry prompt when the connection returns. |
| “Update the app to open this file” | Use a build that supports the attachment format. |
| “Too large to open on this phone” | Open the file on another Concord client. Mobile caps downloads at 256 MiB. |
| “Can't open: the file is damaged or was changed” | The downloaded file failed its integrity check. Ask the sender for another copy. |
| “Can't preview this file. Hold to share or save” | Use the share action to open it with an app that supports its format. |

## Report a problem someone can reproduce

Record the platform, OS version, app version or source revision, and whether you used a simulator or a physical phone. Include the last action that worked, the next button you tapped, and the exact on-screen error. For a file problem, give its type and approximate size. Leave account credentials, codes, session tokens, decrypted messages, and private files out of the report. For a suspected vulnerability, use the [private reporting instructions](https://github.com/Concord-Voice/Mobile/blob/main/SECURITY.md).
