Does this build read encrypted messages on your phone? Start with the app revision, operating system, and action you need to check. A compiler can produce an APK without ever opening a chat.

## Pick the check that answers your question

| Question | Where to look | What a successful check shows |
| --- | --- | --- |
| Do the screens and state transitions match the design? | The app's Jest tests and TypeScript check. | The tested code renders or changes state as expected. Jest uses a mock native bridge. |
| Does the app compile with the committed native dependencies? | The iOS and Android build jobs in **Mobile native validation**. | The committed iOS lock supports the simulator build. The Android release target builds unsigned. |
| Can the production bridge open a key on the test runtime? | The platform runtime artifact for that run. | A test entry point exercised native identity and conversation keys, message encryption, and refusal cases on the named runtime. |
| Does the biometric prompt work on this phone? | A physical device with an enrolled biometric. | A successful save and relaunch exercise the phone's own protected storage and prompt. |
| Can this account read and send to this server? | An existing account and a conversation on the intended server. | A received message decrypted locally and the server acknowledged a reply. |

## Read one native validation run

1. Open [Mobile native validation](https://github.com/Concord-Voice/Mobile/actions/workflows/mobile-native.yml).
2. Select the run for the revision you want to test. If it was rerun, record the attempt number.
3. Open **iOS lock resolution and simulator build** or **Android unsigned release build**.
4. On the run summary, find the artifact starting with `mobile-ios-runtime-` or `mobile-android-runtime-`.
5. Check `runtime.json` for the test result. Check `vector-tests.json` for the platform's compatibility test result.

An artifact can contain failure diagnostics. Its presence alone says nothing about whether the checks finished. The separate `mobile-pod-lock-` artifact contains a candidate CocoaPods dependency lock. The iOS job checks the committed lock separately. A simulator cannot answer a challenge that requires physical Apple App Attest hardware.

The iOS deployment target is 16.0. The Android minimum API level is 26, the target is 36, and the compile SDK is 37. The Android validation guest runs API 36. A build with API 26 as its minimum does not establish that someone tested it on an API 26 phone.

## Check the user path on a device

Use a test account and an existing conversation with another test participant.

1. Log in on the intended server. Confirm that **Messages** lists the conversation.
2. Open it and read a known test message. Seeing the row alone does not show that its key opened.
3. Send a short, recognizable reply. Have the second participant confirm receipt.
4. Ask the second participant to send a small photo. Verify that the image appears when you scroll to it.
5. For biometric resume, reopen the app and complete the phone's prompt. Confirm you can still read the test message.
6. Select **You** → **Log out**. Relaunch and confirm that the app asks for sign-in again.

Record the device model, OS, source revision, server type, and the steps you actually completed. Keep simulator, emulator, and physical-device results separate. Leave test credentials and message content out of shared logs.

Earlier framework evaluations explored calling and background behavior. The current mobile UI offers text DMs and received attachments. Its **Servers** and **Alerts** tabs say **Coming next.** For the current component boundaries, read [How it works](https://github.com/Concord-Voice/Mobile/wiki/How-it-works).
