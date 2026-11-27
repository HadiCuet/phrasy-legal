# Phrasy — Privacy Policy

**Effective date:** November 27, 2026

Phrasy is an AI writing app. You type, paste or dictate a draft, or pick a photo or a chat screenshot, choose a few options, and Phrasy writes ready-to-use versions in your own voice: posts, replies, bios, emails, letters, poems and more. This policy explains, in plain English, what data the app handles and the choices you have.

---

## 1. Who we are

Phrasy is an iOS app developed and operated by **Abdullah Al Hadi** (publishing as Mukashi) ("we", "us"). For the purposes of the EU/UK/EEA General Data Protection Regulation (GDPR) and the California Consumer Privacy Act (CCPA/CPRA), Abdullah Al Hadi is the **data controller** for personal data handled through the app. For any privacy question, contact **mukashi.dev@gmail.com**.

---

## 2. Data we collect

### An anonymous account (no name, email, or password)

On first launch, Phrasy creates an **anonymous account** for your device using Firebase Authentication's anonymous sign-in. **No name, email address, phone number, or password is ever requested or collected.** This anonymous account is a random identifier kept on your device; we cannot use it to look up who you are. The small amount of data our backend keeps (below) is keyed to this anonymous ID.

### On your device

Phrasy keeps your writing on your device, using Apple's SwiftData framework, iOS user defaults and the iOS Keychain:

- **Your history**: what you typed, pasted or dictated, the options you chose, and the versions Phrasy wrote, including your tweaks and your own edits, with your favorites and which versions you copied or shared.
- **My voice**: the samples you add (things you wrote, a short passage you dictate, or your answers to three quick questions) and the style traits Phrasy noticed in them.
- **My business**: the business name, what you sell, who buys, and a link, if you fill them in for the Marketing card.
- **Settings**: your name (used to sign emails and letters), your default output language, versions per result, emoji default, the settings each card remembers, and your onboarding answers.
- **Purchase and free-use state**: whether Phrasy PRO is active on this device, and how many free writes you have used today.

**Your history, voice samples and business details stay on your device. We do not keep a copy.**

### On our backend (Firebase)

Phrasy writes your text on our server, but **our server does not keep what you write**. It stores only:

- **Per-account operational data**: when the account was created and last active, usage counters (the daily and hourly counts used for fair-use limits), token and cost totals for the AI generation your account has used, and any limit applied to your account.
- **Subscription status**: if you buy Phrasy PRO, your entitlement (product, Apple's original transaction ID, expiry) and Apple's notices of renewals, expiries and refunds (see "In-app purchases" below).

### Sent to Anthropic's AI model to write your text

When you write, rewrite, tweak or ask for new versions, change a setting on a result, save My voice samples, or try your voice, our backend sends what is needed for that request to **Anthropic's Claude AI model**:

- the text you typed, pasted or dictated, and any detail you add;
- the options you chose, such as the card, tone, length, platform, occasion and language;
- your **My voice** samples (up to about 1,500 characters) and the traits you kept on, so the result matches your style;
- for the Marketing card, your **My business** details;
- for Post and Bio, a **photo** you pick; for Reply, a **screenshot of a chat** you pick.

**A chat screenshot shows other people's names and messages.** It is sent only to work out who said what and to write your reply. Pick only screenshots you are comfortable sharing this way.

We send this content without your account ID, name or email. Our backend passes it through to Anthropic and **does not store it**: nothing you write, and no photo or screenshot, is saved on our servers or written to our logs. Anthropic processes it to generate the result. Under Anthropic's commercial terms, it may not train its models on this content. Anthropic automatically deletes it within 30 days, unless it must keep it longer to enforce its Usage Policy or comply with the law. If its automated safety systems flag content, Anthropic may keep it for up to 2 years, and the safety scores for up to 7 years. Anthropic's safety systems may decline a request; then nothing is written and no free write is used. We do not send your content to any other AI vendor.

### Firebase Analytics

We use Firebase Analytics, configured **without** advertising-identifier support (no IDFA, no ad personalization, no cross-app tracking, no ads), to understand which features are used. It collects:

- A per-install device identifier (a Firebase app-instance ID) that resets if you reinstall.
- Device model, OS version, app version, language, and country (derived from IP, then discarded by Google).
- Categorical feature-usage events. For example: a screen was viewed (by name); onboarding was completed (and which kinds of writing you picked); a card was opened; a write was requested (the card, tone, input type such as text, voice, photo or screenshot, and language); a result was copied or shared, or handed to another app (which app); a version was tweaked (which kind of tweak); new versions were requested; a setting was changed on a result; My voice was set up (which way); the free limit was reached; the paywall was shown; a plan was selected; a purchase started, completed, was cancelled or failed (product ID and, on failure, a reason code, never price, receipt or payment details); a restore was started and its outcome; the App Store review prompt was shown; or a request was declined.

**We never send** your text, photos, screenshots, voice samples or business details to Analytics, only the categorical events listed above. **We do not request App Tracking Transparency** and never read your device's advertising identifier. Phrasy does **not** use Firebase Crashlytics, any other crash-reporting SDK, or any other third-party analytics or advertising SDK.

### Firebase App Check

Phrasy uses Firebase App Check (Apple's App Attest) to confirm that requests to our backend come from a genuine, unmodified copy of the app (anti-abuse). App Check tokens are attestations about the app binary and device, not personal data.

### Server logs

Like most online services, our backend keeps technical logs: your anonymous account ID, which card and language you used, how many versions were written, token counts and estimated cost, usage limits, declined requests, errors, and purchase events. Google's infrastructure also records standard request data, such as IP address, app version, and time. We use these logs to run the service, fix faults, and stop abuse, and **we never write your text, photos or screenshots to them**. They are deleted automatically after 30 days.

### In-app purchases (Phrasy PRO)

Phrasy offers **Phrasy PRO**, an auto-renewing subscription (weekly, monthly, or yearly, with no free trial), handled entirely through Apple's StoreKit 2. **Apple processes the payment**: your card and billing details are never seen by the app or by us. To connect a purchase to your anonymous account, the app attaches a random token to it and sends our backend the transaction ID. Our backend confirms the purchase, and can look up its status, through Apple's App Store Server API, and Apple notifies it of renewals, expiries, and refunds. Your entitlement is stored on your device and on our backend, keyed to your anonymous ID, so limits and access work correctly. These records do not include your name or Apple Account. **Restore Purchases** asks Apple (not us) which products are tied to your Apple Account.

### Copying, sharing, and sending to other apps

When you tap **Copy**, Phrasy puts the text on your iPhone's clipboard. When you tap a button such as **Instagram**, **WhatsApp**, **X**, **Threads**, **LinkedIn**, **Facebook**, **TikTok**, **YouTube** or **Mail**, Phrasy copies the text, opens that app, and, where the app allows it, fills the text in for you. **Share** uses iOS's standard share sheet. What happens next is between you and that app; we never receive a copy.

### Dictation (microphone and speech recognition)

Where Phrasy shows its own **Dictate** button, or when you choose **Talk for 20 seconds** to set up My voice, you can speak instead of typing. This happens only when you tap that button:

- The first time, iOS asks for **Microphone** and **Speech Recognition** permission. You can decline, and everything else in the app keeps working.
- Audio is captured only while dictation is running, and stops the moment you finish or leave the screen.
- **We never receive or store the audio.** It is not sent to our backend, to Anthropic, or to Analytics, and Phrasy does not keep a recording.
- Transcription runs **on your device** wherever iOS supports on-device recognition for your language. Where it does not, iOS sends the audio to **Apple's** speech-recognition service to transcribe it, under the [Apple Privacy Policy](https://www.apple.com/legal/privacy/). That exchange is between you and Apple; we have no access to it.
- The **transcribed text** appears as if you had typed it. From there it is treated like any other text you type. A My voice passage is saved on your device as a voice sample.
- The microphone on the iOS keyboard is Apple's own dictation, not part of Phrasy. The app receives only the text, as if you had typed it.

### Photos and screenshots

Phrasy uses iOS's **photo picker**, which needs no permission: the app receives only the one photo or screenshot you pick and cannot see the rest of your library. Phrasy makes a smaller copy, sends it with that one request (see above), and does **not** save it in your history.

### Emailing us

If you email us, we receive your email address and whatever you write, and we use them only to help you. **Help** in the Me tab starts an email that includes your app version, device model, iOS version, and anonymous **Account ID**, which lets us find the little data our backend keeps; you can see and edit all of it before sending. Our mailbox is hosted by Google (Gmail).

---

## 3. Permissions the app asks for

Phrasy asks for two optional permissions, each only at the moment you first use the feature that needs it. Decline either and the rest of the app keeps working normally.

- **Microphone**: to capture audio while you dictate with Phrasy's Dictate button or Talk for 20 seconds, and only while dictation is active.
- **Speech Recognition**: to turn that audio into text (see "Dictation" in Section 2).

To use a photo or a screenshot, Phrasy uses iOS's photo picker, which needs no permission. Phrasy does **not** request access to your contacts, camera, location, notifications, calendars, motion data, or health data.

---

## 4. How we use this data

- **On-device data** gives you your history, your voice and your settings, offline and fast.
- **Your anonymous account and the small amount of backend data** let our backend apply free-tier and fair-use limits, keep your PRO entitlement in sync, prevent abuse, and monitor operating cost and revenue.
- **Content sent to Anthropic** exists solely to write the result you asked for and for Anthropic's own safety checks.
- **Dictated audio** is used only to produce the text that appears in the box you are typing into. We never receive or store it.
- **Firebase Analytics** tells us, in aggregate, which features are used and where people get stuck, so we can decide what to fix or improve. We look at counts, not individuals.
- **Server logs** help us run the service, fix faults, and stop abuse. **Emails to us** are used only to help you.

We do **not** sell your personal information, and we do not share it for cross-context behavioural advertising (as those terms are defined under the CCPA/CPRA). We do not build advertising profiles or share data with data brokers.

**Legal bases (EEA, UK, Switzerland).** We process your data to provide the service you ask for (contract); for our legitimate interests in keeping it secure, preventing abuse, and understanding usage in aggregate; and where the law requires it. You can object to processing based on legitimate interests at any time (see Section 7). Optional features that need an iOS permission rely on your choice, which you can change in iOS Settings.

---

## 5. Who we share data with

- **Google LLC** (and, for EEA/UK/Swiss users, Google Ireland Limited) operates **Firebase and Google Cloud** (Authentication, Cloud Functions, Cloud Firestore for usage counters and subscription status, logging, App Check, and Analytics) as our service provider, under the [Firebase Data Processing Terms](https://firebase.google.com/terms/data-processing-terms) and [Google Privacy Policy](https://policies.google.com/privacy).
- **Anthropic, PBC** processes the content described in Section 2 through its Claude API to write and safety-check text, under [Anthropic's Privacy Policy](https://www.anthropic.com/legal/privacy) and [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms).
- **Apple Inc.** processes your in-app purchases, tells our backend about them (see "In-app purchases" in Section 2), and, where on-device speech recognition is unavailable for your language, transcribes dictated audio, under the [Apple Privacy Policy](https://www.apple.com/legal/privacy/).
- We may also disclose information where required by valid legal process.

No other third-party analytics, advertising, or tracking SDK is bundled in the app. These providers primarily process data on servers in the **United States**; for EEA/UK/Swiss users, international transfers rely on Standard Contractual Clauses incorporated into each provider's terms.

---

## 6. How long we keep it

- **On-device data**: kept on your device until you delete it in the app or uninstall the app. The exceptions are your anonymous sign-in and the count of free writes you have used, which iOS keeps in its Keychain after an uninstall, so reinstalling doesn't reset them.
- **Backend usage data, entitlement and purchase status**: retained so limits, access and our accounting keep working; erased on request (see Section 7), except where the law requires us to keep a record.
- **Firebase Analytics**: retained by Google per Firebase's default event retention (up to 14 months).
- **Server logs**: deleted automatically after 30 days.
- **Emails to us**: kept in our mailbox until we no longer need them to help you, or until you ask us to delete them.
- **Copies held by Anthropic**: kept for the periods described in Section 2, which we don't control.

---

## 7. Your rights and choices

- **Delete on your device**: delete any item in History, remove My voice samples, or change any setting directly in the app; uninstalling removes your history, voice and settings from the device.
- **Erase your backend data**: because we don't collect a name or email, we can't look you up automatically. Use **Help** in the Me tab, which adds your Account ID, or email **mukashi.dev@gmail.com**, to request deletion of the account data stored on our backend, and we will locate and erase it.
- **Turn off analytics system-wide**: iOS **Settings → Privacy & Security → Analytics & Improvements → Share iPhone Analytics**.
- **Access, correction, erasure, portability, restriction, or objection** under GDPR (EEA/UK), LGPD (Brazil), CCPA/CPRA (California), or similar laws: email **mukashi.dev@gmail.com** and we'll respond within 30 days.
- **Lodge a complaint** with your local data-protection authority if you're in the EEA, UK, or Switzerland, though we'd appreciate the chance to help first.

---

## 8. Children's privacy

Phrasy is a general-audience writing app and is **not directed to children under 13** (or the minimum age in your country). We do not knowingly collect personal information from children. If you believe a child has used the app and provided us information, email **mukashi.dev@gmail.com** and we will address it.

---

## 9. Security

- On-device data is stored in iOS's app sandbox.
- Our backend keeps no content you write, and its usage data is protected by security rules that block direct access; administrative access is limited to us as the operator, for running and supporting the service.
- Data sent to our backend, Anthropic, and Firebase travels over HTTPS (TLS).
- We deliberately keep our data footprint small: no name or email account database, no copy of your writing, and no card or billing details. No method is perfectly secure, but we will notify you of a breach as required by applicable law.

---

## 10. Changes & contact

If we change this policy, the new version replaces this page and the "Effective date" above is updated; material changes (for example, a new third-party service or a new category of data) are noted in the app's release notes. This policy applies alongside our [Terms of Use](terms.html).

Questions, requests, or complaints: **mukashi.dev@gmail.com**.

---

© 2026 Abdullah Al Hadi (Mukashi). Phrasy.
