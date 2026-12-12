<p align="center">
  <img src=".github/readme-banner.svg" alt="arxlo banner" width="100%">
</p>

# Arxlo

**A native research reader for papers, public-domain books, and articles.**

Arxlo brings arXiv papers, public-domain book summaries, and RSS articles into one calm reader with Light, Sepia, and Dark themes, highlights, notes, bookmarks, collections, offline saving, search, and a daily reading goal.

## Stack
Expo, React Native, and TypeScript. Offline-first, local library.

## Status
Built and locally verified: 47 test suites, 419 tests, Android export builds. Device testing and store release are still pending. This repository is a showcase only and contains no source code.

## EAS setup notes (12 December 2026)

Checked against the local project config on 12 December 2026:

- `eas.json` defines three profiles: `development` (internal distribution, development client), `preview` (internal distribution, Android APK), and `production` (auto-increment, production channel). EAS CLI version floor is `>= 16.0.0`.
- App identity is set: version 1.0.0, Android package and iOS bundle ID `com.yashdashrath.arxlo`, Android versionCode 1, compile/target SDK 36, min SDK 24, iOS deployment target 16.4.
- Not done yet: there is no EAS project ID in `app.json`, so Expo login and project linking have not happened, and there is no preview build or device test result to report. The next steps, run by Yash on his PC from the project folder, are `npx eas-cli@latest login`, then `npx eas-cli@latest init`, then `npx eas-cli@latest build --profile preview --platform android`, then install and open the APK on his phone.
- Flagged for that step: `app.json` enables over-the-air updates checked on load, but with no EAS project linked yet that check has nowhere to resolve. Verify the update URL and channel after `init` before claiming OTA updates work.

## Legal and trust audit (12 December 2026)

One-app legal/trust rotation item for Arxlo, checked against the local project on 12 December 2026:

- Privacy policy is written (effective 27 November 2026) but not hosted yet. Hosting it at a public URL is still a store-submission blocker.
- SDK and data audit: no accounts, ads, analytics, crash-reporting, or tracking SDK in the dependency list. Network use is limited to fetching reading material the user asks for: the arXiv API and paper PDFs, RSS feeds (user-added plus defaults), and the Expo update check noted above.
- Local data and deletion: library, collections, highlights, notes, history, and settings stay on device (SQLite and local settings). Deletion controls exist in the app: remove bookmarks, collections, highlights and notes, clear history, and Reset All Data in Settings.
- Content rights: seeded book summaries cover public-domain books only and are labelled as summaries with links to the source text. arXiv papers and RSS articles remain their authors' and publishers' content; Arxlo shows what the feed or API provides and links out to the original.
- Accessibility: accessibility labels are present across controls, inputs, and cards, but a TalkBack/VoiceOver pass on a real device is still pending, so no accessibility claim is made yet.
- Not applicable, marked honestly instead of adding fake policies: refund policy (no payments), cookie policy (no web tracking or cookies in the app), unsubscribe link (no marketing email), and form consent (no account or personal-data forms).
- Still open before store release: IP India trademark search for the Arxlo name, privacy-policy hosting, device screenshots, and content-rating questionnaires at submission time.

## Author

Built by [Yash Dashrath](https://github.com/yashdashrath18), founder of Yash MediaWorks, Pune.

See [NOTICE.md](NOTICE.md) for rights.
