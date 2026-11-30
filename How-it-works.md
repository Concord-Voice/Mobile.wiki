When you tap a conversation, the phone has two things to do. It needs permission to fetch your messages. It also needs a key to read them. Here is where each comes from.

## Sign-in and the next launch

The React Native screen sends your login to the control plane. If the server asks for a second factor, the app offers the code methods your account supports. Those can include an authenticator code, an emailed code, and a backup code. A passkey-only account needs another client.

The server sends back your wrapped identity key and its salt. The phone uses the password and Argon2id to open that key in native code. For an older key format, the app tells you it cannot open the account. Retrying the same password leaves the key format unchanged.

For the next launch, the phone can keep two records. One lets it renew the server session. The other holds your local identity. iOS protects the identity in the Keychain with Face ID or Touch ID. On Android, a hardware-backed Keystore key protects an encrypted file, and a strong biometric authorizes its use. Android can prompt when you first save the identity as well as when you reopen it.

You can still use the current session if the phone cannot save the identity. Next time, use your password. A canceled biometric prompt leaves the saved session available for another attempt. See the [session store](https://github.com/Concord-Voice/Mobile/blob/main/src/state/session.ts).

## From the conversation list to a text reply

1. **Messages** fetches the conversation list over HTTPS.
2. Tap a conversation. The app gets a socket ticket and subscribes to new messages before it asks for the newest history page.
3. For each required key version, the phone gets your wrapped copy of the conversation key. Native code opens the key and decrypts the message.
4. The app matches live and historical messages by ID. A message that arrives while history loads appears once.
5. Write a reply and tap **Send**. Native code encrypts the text. The socket sends it to the server and waits for acknowledgment.

The app shows a row for a message it cannot decrypt. It holds the conversation's read receipt if the newest row is unreadable. Closing a conversation releases its native key handles. The next time you open it, the app fetches the newest page again. See the [conversation code](https://github.com/Concord-Voice/Mobile/blob/main/src/state/conversation.ts).

## A message from before a key change

A conversation key has a version, also called an epoch. History can include messages from several epochs. The phone asks for the wrapped key for each version it needs. It reuses the native handle while the chat stays open. Some older senders omitted the version or labeled rows as version one. The client can try the current key for these older rows.

For a text reply, the phone starts with the current epoch from the control plane. A later message that decrypts under a newer epoch can move sending to that key. The app does not start a rotation itself. A failed key lookup leaves a visible row. The client briefly waits before it requests the same missing epoch again.

## What happens to an attached file

The phone fetches encrypted file bytes over HTTPS with the authorized session. If the server supplies a file key version, the app asks for that version. Otherwise it uses the current conversation key. Native code decrypts the file into the temporary attachment directory. The chat uses the local file for previews and video playback.

The app reuses a file only inside its original conversation and session. It tries to keep opened files under 256 MiB and removes older files first. A file in use by a video player or a share action can stay longer. Sign-out and the next launch clean up temporary attachments. Once you export a copy, the chosen app or folder controls that copy.

## What stays on the phone

JavaScript sees text so it can draw the chat. It refers to private keys through handles. The native module holds the unwrapped keys. The session record stores what the app needs to renew its connection. It lives apart from the identity that opens your messages. Session expiry starts local cleanup, including temporary attachment files.

The app can answer an App Attest challenge on a supported physical iOS device. Android has native message encryption but no App Attest equivalent in this client. A messaging key and an app attestation serve different purposes. The first opens your conversation. The second lets a server check the app that made a request.

See the [typed bridge](https://github.com/Concord-Voice/Mobile/blob/main/src/ConcordCrypto.ts) and [platform implementations](https://github.com/Concord-Voice/Mobile/tree/main/native/ConcordCrypto).

For the component map and protocol details behind this guide, read the [Mobile architecture reference](https://github.com/Concord-Voice/Mobile/blob/main/docs/architecture.md).
