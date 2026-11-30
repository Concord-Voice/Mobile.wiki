Start with what you still have. A saved phone sign-in, a two-step backup code, and an account recovery key solve three different problems.

| What you have | What it can do |
| --- | --- |
| The password and a working two-step method | Sign in on the same server, including on a new phone. |
| A saved sign-in on this phone | A biometric check can reopen the local identity and renew the existing server session. |
| A two-step backup code | Satisfy the second factor if the server offers **Backup code** after the password. |
| An account recovery key or an eligible trusted device | Use Desktop's account recovery flow to try to retain access to encrypted history during a password reset. |

## I canceled the phone prompt

Return to the sign-in screen. If you see **Unlock with Face ID** or **Unlock with Fingerprint or face unlock**, use it to retry. You can also enter your credentials. A canceled prompt alone leaves the saved record in place.

If the phone reports a biometric lockout, follow its system prompt. The mobile app can retry an available saved sign-in. If the enrolled biometrics changed and the saved identity disappeared, sign in with the password again.

## I have a replacement phone

Install the mobile app and enter the address of the same Concord server. Use your email, password, and a two-step method available to your account. The new phone opens the account's wrapped identity through a fresh sign-in. A device-only saved sign-in from the old phone cannot transfer through this flow.

After login, open **Messages**, then a known conversation. A successful sign-in opens the list. Decrypting a particular message also requires the account's copy of its conversation key. An unreadable row tells you which part still needs attention.

## I lost the authenticator or forgot the password

If you know the password, sign in and inspect **Two-step check**. Use **Emailed code** or **Backup code** only if the screen offers that method. A backup code cannot replace the password or decrypt a message. A phone that offers biometric resume may still open its saved session. That button cannot display or change the password.

Mobile has no **Forgot password?** screen. On Desktop, select **Forgot password?** at login to open **Account Recovery**. Follow the email verification step. If available, use your recovery key or **Recover from trusted device instead** to recover your existing identity. The mobile **You** tab has no trusted-device approval control.

If Desktop shows **Warning: Permanent Data Loss**, stop and read it. Continuing through that reset without recovering the old key permanently loses access to past encrypted messages. Recovering access to an account and recovering the key for its history are separate outcomes. For the current Desktop screens, see the [account recovery implementation](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Auth/AccountRecovery.tsx).

## I can sign in, but one message will not open

Stay signed in. Go back and reopen that conversation once. A missing conversation key or damaged attachment can affect one item even while other messages work. Resetting an account is unnecessary for that check.

Look up the [on-screen error](https://github.com/Concord-Voice/Mobile/wiki/Connection-and-sign-in-errors). To set up the phone again, follow [sign-in and saved sessions](https://github.com/Concord-Voice/Mobile/wiki/Sign-in-and-saved-sessions).
