# Trade Circle

A small-group barter app built around a simple question. What do you have, and what do you need?

[Download the Android beta](https://github.com/karthickraj-engineer/trade-circle/releases/latest) · [Give feedback](https://github.com/karthickraj-engineer/trade-circle/issues/new) 

## Five-person pilot

Install the signed APK from Releases on Android 8 or later. Tap **Open Trade Circle** and sign in with the invited ChatGPT account. The Android app uses a browser Custom Tab for the hosted marketplace, with a browser fallback. Access is invitation-only. Downloading the APK does not grant membership.

Try a post with two photos, a quantity and a wanted-item note. Ask a second member to bid. Both people can chat before accepting. Once both accept, the post leaves the feed. Confirm receipt and rate the item. Use sample goods for testing.

## Feedback

Include the app version, Android version, the steps you took, what you expected and what you saw. GitHub issues are public. Keep messages, faces, contact details, sign-in links and private photos out of reports.

## Updates

Check Releases for a newer APK. Install it over the existing app. Android updates require the same application ID and signing certificate plus an increased version code. The hosted UI can be updated independently.

## Source

- `android` contains the native Android entry point and signing build script.
- `client` contains the Expo source, including a local demo.
- `cloud` contains the invitation-only Worker, build script and local tests.

See [BUILD.md](BUILD.md) for setup, deployment and limits. MIT licensed. See [NOTICE.md](NOTICE.md) for third-party components.
