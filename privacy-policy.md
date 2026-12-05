# Phrasy — Privacy Policy

**Effective date:** December 5, 2026

Phrasy is an AI writing app that writes and rewrites text in your own voice. You type, paste, or dictate a draft, or pick a photo or a chat screenshot, and Phrasy writes ready-to-use versions: social posts, replies, bios, emails, letters, poems, and more. This policy explains, in plain English, what data the app handles and the choices you have.

---

## 1. Who we are

Phrasy is an iOS app developed and operated by **Abdullah Al Hadi** (publishing as Mukashi) ("we", "us"). For the purposes of the EU/UK/EEA General Data Protection Regulation (GDPR) and the California Consumer Privacy Act (CCPA/CPRA), Abdullah Al Hadi is the **data controller** for personal data handled through the app. For any privacy question, contact **mukashi.dev@gmail.com**.

---

## 2. Data we collect

### An anonymous account (no name, email, or password)

On first launch, Phrasy creates an **anonymous account** for your device using Firebase Authentication's anonymous sign-in. **No name, email address, phone number, or password is ever requested or collected for this account.** This anonymous account is a random identifier kept on your device; we cannot use it to look up who you are, because we hold no directly-identifying information about you unless you email us (see "Emailing us" below). What our backend stores about you (below) is keyed to this anonymous ID.

### On your device

The app keeps your writing and settings on your device (using Apple's SwiftData framework, iOS user defaults, the iOS Keychain, and a protected file for drafts):

- **Your history** — for each write: what you started from, the settings you chose, and the versions Phrasy wrote, with your favorites and which version you copied or shared.
- **My voice** — your personal voice and, if you set one up, your work voice: the samples you add (things you wrote, or what you said in a 20-second talk, as text), your answers to three quick questions, and the traits Phrasy noticed, with the ones you switched off.
- **My business** — your business name, what you sell, who buys, and a link, if you fill them in. Phrasy uses them for the Marketing card.
- **Settings** — your name, if you add it (Phrasy signs your emails and letters with it and uses it in the speeches it writes for you); **Writing as**, if you choose a woman or a man, so languages that mark gender write about you that way; your defaults for output language, number of versions, and emoji; the settings each card remembers; and onboarding state.
- **Unfinished drafts** — what you've typed into the Rewrite field or a card, so you can finish it later, including what Phrasy read from a chat screenshot you picked and a conversation you continued with their next message. A draft stays until you discard it or for a week after you last changed it. The file can only be read while your phone is unlocked and is left out of device backups.
- **Purchase and free-use state** — whether Phrasy PRO is currently active on this device, and how many free writes you've used, and which cards you've tried for free.

**Your history, My voice, and My business stay on your device. Our server does not keep a copy.**

### On our backend (Firebase)

Phrasy writes your text on our server, but **our server does not store what you write**. It stores only:

- **Usage counters** — how many writes, and how many helper requests (reading a chat screenshot, suggesting answers, or your voice traits and Try it), your account has made this hour and today, used for the hourly and daily limits.
- **App configuration** — values such as the free limit and the hourly and daily caps, which are the same for everyone and hold nothing about you.

It stores **no** subscription status and **no** purchase records. Whether you have Phrasy PRO is kept only on your device, and purchases appear only in our server logs (see "In-app purchases" below).

Because we operate this backend, we can access this data. We use it to run usage limits, prevent abuse, and provide support. It is not linked to a name or email, because we don't collect one, unless you contact us yourself. We do not sell it, use it for advertising, or share it with anyone except the service providers in Section 5.

### Sent to Anthropic's AI models to write your text

When you write, tweak a version, ask for new versions, or change a setting on a result, the app sends what that request needs to our server, which passes it to **Anthropic's Claude AI models** to write the result. Our server runs on Google Cloud in the United States. Depending on the card, a request includes:

- the text you typed, pasted, or dictated, and any detail or change you describe;
- the card and the settings you chose, such as tone, length, platform, occasion, language, and number of versions;
- the version you're changing, when you tweak one;
- your **My voice** samples and traits (up to about 1,600 characters), when My voice is on, so the result sounds like you;
- your **My business** details, for the Marketing card;
- your name, when Phrasy signs an email or letter with it or writes a speech for you;
- your **Writing as** choice, when you've picked a woman or a man, with every result;
- a **photo** you add to a social post;
- a **chat screenshot** you pick for a reply (see below).

Your My voice samples are also sent when you save them, so the AI can list the traits it notices, and when you tap **Try it**, to show a sentence with and without your voice. On a reply, tapping **Suggest answers** sends their message or the chat the same way, so the AI can suggest what you might say, and Phrasy does this too right after it reads a chat screenshot you picked. Suggestions don't use a write. If what you write mentions other people, such as a friend's name in a birthday post, that text is sent the same way, so only include what you're comfortable sharing.

**Our server stores none of it.** It passes each request to Anthropic and sends the result back to the app. No text, photo, or screenshot is saved on our servers or written to our logs, and we don't send your account ID with it. Anthropic processes it to write the result; under Anthropic's commercial terms, it may not train its models on this content. Anthropic automatically deletes it within 30 days, unless it must keep it longer to enforce its Usage Policy or comply with the law. If its automated safety systems flag content, Anthropic may keep it for up to 2 years, and the safety scores for up to 7 years. Anthropic's AI may decline a request; then nothing is written, and it doesn't count as a write. We do not send your content to any other AI vendor.

### Chat screenshots show other people's messages

For a reply, you can pick a screenshot of a chat. **It can show other people's names and messages.** Phrasy sends it to our server and on to Anthropic only so the AI can read the chat, suggest answers and write your reply, and shows you what it read before writing. Our server does not keep the screenshot or the messages in it. Anthropic handles it as described above. Pick only screenshots you're comfortable sharing this way.

### Firebase Analytics

We use Firebase Analytics (configured **without** advertising-identifier support — no IDFA, no ad personalization, no cross-app tracking, no ads) to understand feature usage. It collects:

- A per-install device identifier (a Firebase app-instance ID) that resets if you reinstall.
- Device model, OS version, app version, language, and country (derived from IP, then discarded by Google).
- Categorical feature-usage events — for example: an onboarding screen was viewed or skipped (which one), a card was opened, a write was requested (the card, tone, input type such as text, voice, photo, or screenshot, and language), a result was copied, shared, or handed to another app (which app), a version was tweaked (which kind of tweak) or flipped back to an earlier text, new versions were requested, a setting was changed on a result, suggested answers were asked for or picked on a reply, a reply was continued with their next message, the suggestion to set up My voice was shown or accepted, My voice was set up (which way), a free write was used, the free limit was reached, the paywall was shown, a purchase was made, a request was declined, or a screen was viewed (which screen).

**We never send** what you write, your name, your Writing as choice, photos, screenshots, voice samples, or business details to Analytics — only the categorical events listed above. **We do not request App Tracking Transparency** and never read your device's advertising identifier. Phrasy does **not** use Firebase Crashlytics, any other crash-reporting SDK, or any other third-party analytics or advertising SDK.

### Firebase App Check

Phrasy uses Firebase App Check (Apple's App Attest) to confirm that requests to our backend come from a genuine, unmodified copy of the app (anti-abuse). App Check tokens are attestations about the app binary and device, not personal data.

### Server logs

Like most online services, our backend keeps technical logs: your anonymous account ID, the card and language you used, token counts and estimated cost, declined requests, errors, and purchase events (see "In-app purchases" below). Google's infrastructure also records standard request data, such as IP address, app version, and time. We use these logs to run the service, fix faults, stop abuse, and track cost and revenue, and we never write your text, photos, or screenshots to them. They are deleted automatically after 30 days.

### In-app purchases (Phrasy PRO)

Phrasy offers **Phrasy PRO**, an auto-renewing subscription (weekly, monthly, or yearly) handled entirely through Apple's StoreKit 2. **Apple processes the payment** — your card and billing details are never seen by the app or by us. Whether PRO is active is stored only on your device. To connect a purchase to your anonymous account, the app attaches a token derived from your anonymous account ID (it reveals nothing about you) and sends our backend the transaction ID. Our backend confirms the purchase through Apple's App Store Server API, and Apple notifies it of renewals, expiries, and refunds through RevenueCat (see Section 5). Our backend writes each of these purchase events to our server logs, keyed to your anonymous ID: Apple's transaction IDs, the product, purchase and expiry dates, price and currency, and any refund. We use them to track revenue and refunds. They do not include your name or Apple Account, and they are deleted with the logs after 30 days. Analytics receives purchase events (such as the product and the outcome), never your payment method, receipt, or transaction ID. **Restore Purchases** asks Apple (not us) which products are tied to your Apple Account.

### Copying and sending to other apps

**Copy** puts a version on your iPhone's clipboard. The button next to it opens the app you're writing for — a messaging or social app, or Mail for an email or letter — with your text filled in where that app allows it, or copied and ready to paste. **Share** uses iOS's standard share sheet. Where the text goes next is entirely your choice, under that app's terms — we never receive a copy.

### Dictation (microphone and speech recognition)

Where Phrasy shows its own **Dictate** button, or when you talk for 20 seconds to set up My voice, you can **speak** instead of typing. This happens only when you tap that button:

- The first time, iOS asks for **Microphone** and **Speech Recognition** permission. You can decline, and everything else in the app keeps working.
- Audio is captured only while dictation is running, and stops the moment you finish or leave the screen.
- **We never receive or store the audio.** It is not sent to our backend, to Anthropic, or to Analytics, and Phrasy keeps no recording of it.
- Transcription runs **on your device** wherever iOS supports on-device recognition for your language. Where it does not, iOS sends the audio to **Apple's** speech-recognition service to transcribe it, under the [Apple Privacy Policy](https://www.apple.com/legal/privacy/). That exchange is between you and Apple; we have no access to it.
- The **transcribed text** appears exactly as if you had typed it. From there it is treated like any other text you type — when you write, it travels to our backend and to Anthropic as described above. What you say to set up My voice is saved on your device as a voice sample.
- The microphone on the iOS keyboard is Apple's own dictation, not part of Phrasy. The app receives only the text, as if you had typed it.

### Emailing us

If you email us, we receive your email address and whatever you write, and we use them only to help you. **Help** in the Me tab starts an email that includes your app version, device model, iOS version, and anonymous **Account ID**, which lets us find your data; you can see and edit all of it before sending. Our mailbox is hosted by Google (Gmail).

---

## 3. Permissions the app asks for

Phrasy asks for two optional permissions, each only at the moment you first use the feature that needs it. Decline either of them and the rest of the app keeps working normally.

- **Microphone** — to capture audio while you dictate with Phrasy's Dictate button or talk to set up My voice, and only while dictation is active.
- **Speech Recognition** — to turn that audio into text (see "Dictation" in Section 2).

To add a photo or a chat screenshot, Phrasy uses iOS's **photo picker**, which needs no permission: the app receives only the picture you pick and cannot see the rest of your library. To paste, Phrasy uses iOS's **Paste** button, which needs no permission either: the app reads your clipboard only when you tap it.

Phrasy does **not** request access to contacts, location, motion data, calendars, or health data.

---

## 4. How we use this data

- **On-device data** gives you fast, offline-friendly access to your history, My voice, and settings.
- **Your anonymous account and the usage counters on our backend** let us apply hourly and daily limits and prevent abuse.
- **Content sent to Anthropic** exists solely to write the result you asked for, read a chat screenshot, suggest answers to a reply, list your My voice traits or show Try it, and for Anthropic's own safety checks.
- **Dictated audio** is used only to produce the text that appears in the box you are typing into. We never receive or store it.
- **Firebase Analytics** tells us, in aggregate, which features are used and where people get stuck (e.g., at the paywall) so we can decide what to fix or improve. We look at counts, not individuals.
- **Server logs** help us run the service, fix faults, stop abuse, and track operating cost, revenue, and refunds. **Emails to us** are used only to help you.

We do **not** sell your personal information, and we do not share it for cross-context behavioural advertising (as those terms are defined under the CCPA/CPRA). We do not build advertising profiles or share data with data brokers.

**Legal bases (EEA, UK, Switzerland).** We process your data to provide the service you ask for (contract); for our legitimate interests in keeping it secure, preventing abuse, and understanding usage in aggregate; and where the law requires it. You can object to processing based on legitimate interests at any time (see Section 7). Optional features that need an iOS permission rely on your choice, which you can change in iOS Settings.

---

## 5. Who we share data with

- **Google LLC** (and, for EEA/UK/Swiss users, Google Ireland Limited) operates **Firebase and Google Cloud** — Authentication, Cloud Functions (our server), Cloud Firestore, logging, App Check, and Analytics — as our service provider, under the [Firebase Data Processing Terms](https://firebase.google.com/terms/data-processing-terms) and [Google Privacy Policy](https://policies.google.com/privacy).
- **Anthropic, PBC** processes the content described in Section 2 through its Claude API to write and safety-check text, under [Anthropic's Privacy Policy](https://www.anthropic.com/legal/privacy) and [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms).
- **Apple Inc.** processes your in-app purchases, tells our backend about them (see "In-app purchases" in Section 2), and, where on-device speech recognition is unavailable for your language, transcribes dictated audio, under the [Apple Privacy Policy](https://www.apple.com/legal/privacy/).
- **RevenueCat, Inc.** receives Apple's notifications about your purchases (transaction IDs, the product, dates, price and currency, refunds, and the token derived from your anonymous account ID) and passes them on to our backend, under the [RevenueCat Privacy Policy](https://www.revenuecat.com/privacy). The app contains no RevenueCat code, and RevenueCat never receives what you write or anything else about you.
- We may also disclose information where required by valid legal process.

No other third-party analytics, advertising, or tracking SDK is bundled in the app. These providers primarily process data on servers in the **United States**; for EEA/UK/Swiss users, international transfers rely on Standard Contractual Clauses incorporated into each provider's terms.

---

## 6. How long we keep it

- **On-device data** — kept on your device until you delete it in the app or uninstall the app. The exceptions are your anonymous sign-in and the record of your free use (the free writes used and the cards tried), which iOS keeps in its Keychain after an uninstall, so reinstalling doesn't reset them.
- **What you send to write a result** (text, transcripts, voice samples, business details, your name, your Writing as choice, photos, and screenshots) — never stored on our backend. Our server uses it only for that request.
- **Anonymous account and usage counters** — retained on our backend so limits keep working; erased on request (see Section 7).
- **Firebase Analytics** — retained by Google per Firebase's default event retention (up to 14 months).
- **Server logs**, including purchase events — deleted automatically after 30 days.
- **Emails to us** — kept in our mailbox until we no longer need them to help you, or until you ask us to delete them.
- **Copies held by Anthropic** — kept for the periods described in Section 2, which we don't control.

---

## 7. Your rights and choices

- **Edit or delete on your device** — delete anything in History, and change My voice, My business, your name, or any setting directly in the app; uninstalling removes your history, My voice, My business, and settings from the device.
- **Erase your backend data** — because we don't collect a name or email, we can't look you up automatically. Use **Help** in the Me tab, which adds your Account ID, or email **mukashi.dev@gmail.com**, to request deletion of your anonymous account and usage counters, and we will locate and erase them. Without your Account ID we may not be able to find your data; if you've deleted the app, reinstalling it on the same device usually brings the same ID back. Server logs, including purchase events, delete themselves after 30 days.
- **Access, correction, erasure, portability, restriction, or objection** under GDPR (EEA/UK), LGPD (Brazil), CCPA/CPRA (California), or similar laws — email **mukashi.dev@gmail.com** and we'll respond within 30 days.
- **Lodge a complaint** with your local data-protection authority if you're in the EEA, UK, or Switzerland — though we'd appreciate the chance to help first.

---

## 8. Children's privacy

Phrasy is a general-audience writing app and is **not directed to children under 13** (or the minimum age in your country). We do not knowingly collect personal information from children. If you believe a child has used the app and provided us information, email **mukashi.dev@gmail.com** and we will address it.

---

## 9. Security

- On-device data is stored in iOS's app sandbox.
- Our backend stores no text, photos, or screenshots, and no subscription or purchase data — only the usage counters and app configuration described in Section 2. Access to it and to our server logs is limited to us as the operator, for running and supporting the service.
- Data sent to our backend, Anthropic, and Firebase travels over HTTPS (TLS).
- We deliberately keep our data footprint small — no name/email account database, no copy of what you write, and no card or billing details. No method is perfectly secure, but we will notify you of a breach as required by applicable law.

---

## 10. Changes & contact

If we change this policy, the new version replaces this page and the "Effective date" above is updated; material changes (e.g., a new third-party service, a new category of data) are noted in the app's release notes. This policy applies alongside our [Terms of Use](terms.html).

Questions, requests, or complaints: **mukashi.dev@gmail.com**.

---

© 2026 Abdullah Al Hadi (Mukashi). Phrasy.
