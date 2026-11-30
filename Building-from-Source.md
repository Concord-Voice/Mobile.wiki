Run the mobile app from the [Mobile repository](https://github.com/Concord-Voice/Mobile). You need a Mac for iOS. Android builds work on macOS or Linux.

## Choose a platform

| You want to run | Build host and destination | What to expect |
| --- | --- | --- |
| iOS simulator | macOS, Xcode, and an installed iOS simulator runtime. | Run the app UI. A simulator cannot supply an Apple App Attest proof. |
| iOS device | A Mac with Xcode and your own development device. | Use a device build for physical biometric and App Attest checks. |
| Android | macOS or Linux, Android SDK, a running emulator or a connected development phone. | The project compiles with SDK 37. Biometric resume also requires suitable secure hardware and an enrolled biometric. |

## You need

* Use Node.js 22.13+ in 22.x, 24.3+ in 24.x, or version 26 or later.
* For iOS, install Xcode and Ruby 3.2 or newer. Use a Ruby installation that can run the Bundler version in `Gemfile.lock`.
* For Android, install Android Studio and the Android SDK. The native workflow uses JDK 21, compile SDK 37, and build tools 37.0.0. Its emulator runs API 36. See the [native toolchain settings](https://github.com/Concord-Voice/Mobile/blob/main/.github/workflows/mobile-native.yml) for the matching NDK and CMake versions.

## Build and run

If you do not have a checkout, get the public repository first.

```sh
git clone https://github.com/Concord-Voice/Mobile.git
cd Mobile
```

From the root of your checkout, install the locked JavaScript dependencies and run the checks.

```sh
npm ci
npm test
npm run typecheck
npm run lint
```

In one terminal, start Metro and leave it running.

```sh
npm start
```

For iOS, run these commands from the checkout in a second terminal.

```sh
bundle install
(cd ios && bundle exec pod install)
npm run ios
```

For Android, start an emulator or connect your development phone. If this checkout lacks a debug keystore, generate a local debug key once.

```sh
keytool -genkeypair -keystore android/app/debug.keystore -storepass android \
  -alias androiddebugkey -keypass android -keyalg RSA -keysize 2048 \
  -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
```

Run the app from the checkout in the second terminal.

```sh
npm run android
```

The debug key stays on your machine. The unsigned Android release build in CI serves a different purpose.

## Point it at a server

1. In **Server**, enter your control-plane address, such as `https://chat.example.com`. The app adds `/api/v1`.
2. Enter the email address and password for an existing account on that server.
3. Tap **Log in**. If your account requires a code, choose one of the methods the server offers.
4. Open **Messages** and select an existing conversation.

If login works but a chat cannot open its socket, check the server's `ALLOWED_ORIGINS`. The mobile WebSocket sends the exact origin `app://concord-mobile`. Keep it in the list when you customize the server configuration. See the [socket implementation](https://github.com/Concord-Voice/Mobile/blob/main/src/core/socket.ts).

## Good to know

* App Attest needs a supported physical iOS device. A simulator cannot complete a server request that requires a fresh proof.
* An account must use Argon2id to unlock its keys here. An older key format gets a distinct error.
* To see which checks ran for a build, open its [native validation run](https://github.com/Concord-Voice/Mobile/actions/workflows/mobile-native.yml).

## Verify your first launch

A fresh install opens the **Concord Voice** screen with **Server**, **Email**, and **Password** fields. A saved sign-in can show a biometric prompt instead. If Metro starts but the app never appears, check the native build output in the other terminal.

For an existing account, follow [Sign-in and saved sessions](https://github.com/Concord-Voice/Mobile/wiki/Sign-in-and-saved-sessions). To evaluate a build, use the [device test and results guide](https://github.com/Concord-Voice/Mobile/wiki/Check-a-mobile-build).

## Before you open a pull request

Install the local checks from the checkout.

```sh
pipx install pre-commit
pre-commit install --hook-type pre-commit --hook-type commit-msg
```

Semgrep needs `python3.9`. TruffleHog needs a local `trufflehog` binary (`brew install trufflehog` on macOS). The [README](https://github.com/Concord-Voice/Mobile#readme) explains native validation.
