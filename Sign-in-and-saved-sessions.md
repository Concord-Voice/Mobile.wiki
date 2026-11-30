You need the address of the Concord server that holds your account, your email address, and your password. Ask your server operator for the address if you usually open Concord from a shortcut. Mobile has no account creation screen.

## Sign in for the first time

1. Open Concord Voice. You will see **Server**, **Email**, and **Password**.
2. In **Server**, enter the HTTPS address your operator gave you, such as `https://chat.example.com`. Leave off `/api/v1`.
3. Enter the email address and password you use on that server.
4. Tap **Log in**. If your account uses two-step verification, the **Two-step check** screen appears.
5. Complete the code check if necessary. A successful sign-in opens **Messages**.

An empty conversation list still means you signed in. To see a conversation here, start one from another Concord client on the same account and server.

## Complete a two-step check

The screen shows only the code methods your account offers. Choose the method first. The text field takes the name of that method.

| Method | Where the code comes from | What to do |
| --- | --- | --- |
| **Authenticator code** | The authenticator you enrolled for this account. | Enter its current code. Tap **Continue**. |
| **Emailed code** | The email address on the account. | Tap **Email me a code**. Enter the code from the email, then tap **Continue**. |
| **Backup code** | A backup code you saved when you configured two-step verification. | Enter an unused code. Tap **Continue**. |

**Back** leaves the challenge and returns to sign-in. If the screen says the account needs a passkey, use a client that supports passkeys. Mobile cannot complete a passkey-only challenge.

## Reopen a saved sign-in

After password sign-in, the app tries to save your identity behind the phone's enrolled biometrics. Android may ask for a fingerprint or face scan while saving it. If the phone cannot store it, **Messages** still opens. A notice explains why you will need the password next time.

On the next launch, follow the phone's biometric prompt. Canceling returns you to sign-in. If the saved record remains available, tap **Unlock with Face ID** on iOS. On Android, the button reads **Unlock with Fingerprint or face unlock**. The OS handles the actual check. You can also enter your server, email, and password again.

| Situation | What happens next |
| --- | --- |
| You cancel the biometric prompt | You can retry the prompt. Canceling alone does not delete the saved sign-in. |
| Biometric enrollment changes and the saved identity becomes unavailable | The app asks you to log in again to open your messages on this device. |
| The server ends the session | You return to sign-in. Enter your credentials for the same server. |
| Your account uses an older key format | The app explains that it cannot open the key. Another password attempt cannot change the key format. |

## Log out or use another account

1. If you are in a chat, tap **‹ Back** to return to the tabs.
2. Tap **You**.
3. Tap **Log out**. The sign-in screen reappears.
4. To use another account, enter its server and credentials.

Logout clears the active session and asks the phone to erase the saved sign-in and temporary attachments. If the app reports that it could not remove a saved sign-in, log out again if it reopens. A file you already saved elsewhere stays at that destination.

See [connection and sign-in errors](https://github.com/Concord-Voice/Mobile/wiki/Connection-and-sign-in-errors) for the exact messages and the checks that go with them.
