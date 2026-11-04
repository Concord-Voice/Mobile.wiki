Run the mobile app from this repository. You need a Mac for iOS. Android builds work on macOS or Linux.

## You need

* Node.js 22.13 or later in 22.x, 24.3 or later in 24.x, or Node 26.
* For iOS: Xcode, and Ruby 3.2 or newer. The Ruby that ships with macOS is too old, so install one with Homebrew or rbenv.
* For Android: Android Studio and an SDK with API 36.

## Build and run

```sh
npm ci
npm test && npm run typecheck && npm run lint
npm start                                           # Metro, in its own terminal
cd ios && bundle install && bundle exec pod install && cd ..
npm run ios                                         # or: npm run android
```

## Android debug key

The repository refuses keystore files, so make a local debug key once:

```sh
keytool -genkeypair -keystore android/app/debug.keystore -storepass android \
  -alias androiddebugkey -keypass android -keyalg RSA -keysize 2048 \
  -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
```

## Point it at a server

The app connects with the origin `app://concord-mobile`. A server must list that origin in its `ALLOWED_ORIGINS` setting, or it refuses the connection.

## Good to know

* App Attest does not work in the iOS simulator, so attestation checks fail there.
* Release builds are unsigned on purpose until a release key exists.
* Only accounts that use Argon2id key derivation can unlock. An older account gets a clear error instead.

## Before you open a pull request

Set up the local checks:

```sh
pipx install pre-commit
pre-commit install --hook-type pre-commit --hook-type commit-msg
```

Semgrep needs `python3.9`, and TruffleHog needs a local `trufflehog` binary (`brew install trufflehog`). The [README](https://github.com/Concord-Voice/Mobile#readme) has the full detail on native validation.
