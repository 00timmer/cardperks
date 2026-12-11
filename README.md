# CardPerks — Credit & Certificate Tracker

A privacy-first app to track your credit-card **statement credits and certificates**: what you've used, what's still available, and what's about to expire — so you never waste an annual fee or miss an expiring credit.

All data stays **on your device**. No bank login, no account, no subscription.

---

## Platforms & files

| Platform | File / location |
|---|---|
| **Web** | `index.html` (single self-contained file — open in any browser) |
| **Android** | `CardPerks.apk` (debug build, ~4 MB) |
| **iOS** | Capacitor project in `../cardperks-apk/ios` (runs on simulator) |

One shared codebase (`index.html`) is wrapped by **Capacitor 8** for Android and iOS. App ID: `com.cardperks.app`.

---

## Features

- **Add cards by keyword (AI):** type an issuer (e.g. "American Express"), pick your cards from the list, and AI fills in the issuer, annual fee, and all benefits — each with a description.
- **AI scan / update:** paste a benefits page (or URL) to extract or refresh a card's benefits; a diff shows New / Changed / Same before applying.
- **Dashboard grouped by card:** a clean card list; tap a card to expand its benefits. Summary tiles for annual fees, captured YTD, available now, and net vs. fees.
- **Benefit details:** every benefit has a description (what it is + how to use it), shown inline and in full on tap, with a live "Benefit details (AI)" lookup and a web-search button.
- **Airport lounge access:** lounge benefits list the specific lounges at **JFK and LGA**.
- **Event-based usage:** log full or partial use with posting status **Pending → Credited → Reversed**; remaining is calculated, history is preserved.
- **Statuses:** Available · Partially used · Pending · Used · Expired · Locked, plus an "expiring soon" warning. **"Use Next"** view prioritizes by expiry → value → ease.
- **Reset cycles:** monthly / quarterly / semiannual / annual (calendar or card-anniversary) / every-4-years / one-time / custom, with automatic roll-over on open.
- **Annual-fee history & ROI:** per-card fee events and a "captured vs. fee" verdict on the cardmember-year window.
- **Backup:** full JSON export / import.

---

## Tech stack

- Vanilla **HTML + CSS + JavaScript** (no frameworks, no build step).
- **IndexedDB** for storage (localStorage fallback), with schema versioning.
- **Capacitor 8** for the Android (APK) and iOS wrappers.
- **Google Gemini** (`gemini-2.5-flash`, free tier) for card/benefit AI, via Google Search grounding. Falls back to `gemini-2.5-flash-lite` on overload; retries with backoff. Thinking disabled for faster, fuller responses.

> **API keys:** manage in **More → Gemini API keys**. You can add **multiple** keys; if one is rate-limited or rejected, the app automatically falls back to the next, then to a built-in demo key. Keys are stored on-device only. Free-tier limits apply (a busy key can show "quota exhausted"; adding another key avoids interruptions). Don't publish the app file/APK with a key embedded; restrict keys to the Generative Language API and rotate if exposed.

---

## Data model (per benefit)

`name · description · valueType (money | count) · value / allowedQuantity / estimatedDollarValue · period (mode + dates) · effective start/end · enrollment & portal flags · minimum spend · conditional/locked + manual unlock · usage events[] · history[] · source URL · last-verified date`

Usage is **event-sourced** — used/remaining/status are always computed from events, never stored as editable totals.

---

## Build / rebuild

Environment: Java 21 + Android SDK (Homebrew), Xcode 26 + CocoaPods, Node.

**After editing `index.html`, rebuild the wrappers:**

```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home
export ANDROID_HOME=/opt/homebrew/share/android-commandlinetools
export ANDROID_SDK_ROOT=$ANDROID_HOME

# sync latest web into the Capacitor project
cp index.html ../cardperks-apk/www/index.html
cd ../cardperks-apk

# Android APK
npx cap sync android
(cd android && ./gradlew assembleDebug)
cp android/app/build/outputs/apk/debug/app-debug.apk ../cardperks/CardPerks.apk

# iOS (simulator)
npx cap sync ios
xcodebuild -project ios/App/App.xcodeproj -scheme App -configuration Debug \
  -destination 'platform=iOS Simulator,name=iPhone 15' \
  -derivedDataPath build CODE_SIGNING_ALLOWED=NO
```

Install on a connected Android phone: `adb install -r CardPerks.apk`.

---

## Privacy

Never stores full card numbers, CVV, bank credentials, or logins. Last-4 / nickname are optional. All data is local; the only network calls are to the Gemini API for AI lookups (and they send only public card/benefit names, not personal data).

---

## Known limitations

- Debug builds only — a **real iPhone / App Store** needs an Apple Developer account ($99/yr) + signing; **Google Play** needs a signed release build.
- AI extraction can occasionally be inaccurate or hit free-tier rate limits — always reviewable/editable before saving.
- "Open exact official page" links are unreliable (issuer URLs change), so the app shows details in-app + a web-search button instead.

## Roadmap ideas

Detail/build caching · native expiry notifications · dark/light toggle · countable lounge-visit tracking · multi-currency · "Player 2" household sharing · hand-verified template catalog.

---

*Built with Claude Code. Working name: CardPerks. Spec v3.2 / app v1.4.*

## Online

https://00timmer.github.io/cardperks/

AI features (scan a benefits page, list cards by keyword, explain a benefit) now run on NVIDIA models through a Cloudflare Worker relay — the page holds no API key. The AI cannot browse the web, so verify card details on the issuer's site; pasting the issuer's benefits text gives the most accurate scan.
