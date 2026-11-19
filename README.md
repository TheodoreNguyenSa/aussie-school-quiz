# Aussie School Quiz

A free offline quiz game for Australian school students, Years 1–12, built for Android TV / Google TV.

Made by **Toan Nguyen In Oz** — free educational apps and content for the Vietnamese community in Australia.

![School Quiz](https://img.shields.io/badge/platform-Android%20TV%20%7C%20Google%20TV-green)
![Questions](https://img.shields.io/badge/questions-10%2C000-blue)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

## What is it?

Pick your year level, pick a subject, and play a round of quiz questions. Every question comes with an explanation, so the game doubles as revision. No account, no internet needed — everything runs offline on the TV.

## Features

- **Years 1–12** in 5 bands: Years 1–2, 3–4, 5–6, 7–9, 10–12
- **10 subjects, 1,000 questions each (10,000 total)**, each with an explanation
  - Years 1–9: Mathematics, Science, English, HASS, Technology
  - 
  - Years 10–12: English, Mathematical Methods, Specialist Mathematics, Physics, Chemistry, Biology (SACE Stage 2 topics)
- **Find My Gaps (Mathematics & Science):** a short no-timer check that follows wrong answers back through the skills they depend on, pinpoints the exact skill to fix first, and shows a Gap Map with a "Learn it" lesson link and a focused practice round
- **10 interactive lessons:** hands-on lessons that run fully offline, each in four steps — Predict → Explore → Try → Explain
- **Choose your round size:** 10, 20, 30, 50 questions, or All
- **Generated questions in every subject (v1.4.0):** 204 built-in generator functions now create fresh questions in all 10 subjects and all year levels — Mathematics, Science, English, HASS, Technology, Mathematical Methods, Specialist Mathematics, Chemistry and Biology — every round and every Find My Gaps diagnostic. New numbers and contexts each time, so kids can't just memorise answers. Every generated question has a step-by-step solution, and its wrong options are built from real student mistakes; pick one and the app names the slip
- **Review answers:** after each round, see every question marked ✓ / ✗, open any question to see your answer, the correct answer and why
- **Randomised every round:** question order and answer order are shuffled, so the correct answer never sits in a fixed spot
- **20 seconds per question**, +10 points per correct answer, best score saved per subject and round size
- **Music** with an on-screen Music On/Off button (or the MUTE key on the remote)
- **"Buy me a coffee" button** on the home screen (focus with ▼ then OK) — opens the developer's support page in the browser

## Install on your TV

The app is a standard Android TV APK. Pick the easiest method:

### Option A — Downloader (AFTVnews)
1. Install **Downloader** from the Play Store (Android TV / Google TV) or Amazon Appstore (Fire TV).
2. Open Downloader and enter code **6654971** (or the APK link from the latest release below).
3. Tap **Go** to download, then **Install** (allow "Install unknown apps" for Downloader if asked).

### Option B — Send Files to TV
1. Install **Send Files to TV** on your TV and on your phone.
2. Send the APK file from your phone to the TV, then open it with a file manager and tap **Install**.

### Option C — USB
1. Copy the APK onto a USB drive (FAT32).
2. Plug it into the TV, open a file manager, tap the APK and install.

Requires Android 5.0+ (Android TV / Google TV). The app appears as **School Quiz** in your apps.

## Download

Get the APK from the latest release on the [Releases](../../releases) page.

## Support the project

Aussie School Quiz is free and always will be. If it helps your kids, you can support the developer here:

☕ [Buy me a coffee](https://buymeacoffee.com/toannguyeninoz)

Or send directly via PayPal: [paypal.me/ToanNguyen189](https://www.paypal.me/ToanNguyen189)

Your support keeps the app free and funds more questions and subjects.

## Changelog

### v1.4.1 (19 Nov 2026)
- Support dialog now shows a website QR + link (toannguyeninoz.pp.ua) next to Buy Me a Coffee

### v1.4.0 (9 Nov 2026)
- Live question generation expands from Years 7-9 Maths to **every subject and every year level**: 204 generator functions in total (Maths all levels incl. Methods & Specialist, Science, English, HASS, Technology, Chemistry, Biology) — fresh questions in both practice rounds and Find My Gaps
- Science generators carry skill tags, so Science diagnostics in Find My Gaps now include generated questions too
- Every generated question keeps the same guarantees: step-by-step solution, and wrong options built from named student mistakes ("Slip: ...")

### v1.3.0 (9 Nov 2026)
- Years 7-9 Mathematics questions are now generated live by 28 built-in generator functions: fresh questions every round and every Find My Gaps diagnostic, each with a step-by-step solution and wrong answers built from common mistakes — picking one names the slip (e.g. "Slip: Added the denominators")
- Find My Gaps map grows to 27 skills: new Integers, Algebraic Expressions, and Coordinates & Linear Graphs
- Years 7-9 Maths pool is now 1,370 questions (250 written + 1,120 generated)

  ### v1.2.0 (6 Nov 2026)

- New: **Find My Gaps** for Mathematics and Science — answer a few questions and the app traces wrong answers back to the root skill that needs work (built on a skill map of 24 Maths skills and 19 Science skills), shows a Gap Map, and offers a focused practice round on just that skill

- New: **10 interactive lessons** that run fully offline (Predict → Explore → Try → Explain): Place Value, Fraction Bars, Fractions/Decimals/Percentages, Percentages of Amounts, Percentage Increase & Decrease, States of Matter, Forces & Friction, Inside a Cell, Seasons & Earth's Tilt, Energy Transfers

- Mathematics and Science questions are now tagged to individual skills behind the scenes

### v1.1.4 (26 Oct 2026)
- Fixed: background music kept playing after leaving the app with HOME — the watchdog restarted it because it did not know the app was in the background. Music now stays paused while the app is in the background and resumes when you return to it

### v1.1.3 (25 Oct 2026)
- Fixed: the Music button could show Off while the music kept playing — the off state is now enforced (watchdog re-pauses within 2 seconds if the player ever restarts while muted)

### v1.1.2 (25 Oct 2026)
- "Buy me a coffee" button now opens the Buy Me a Coffee page (buymeacoffee.com/toannguyeninoz)

### v1.1.1 (25 Oct 2026)
- "Made by Toan Nguyen In Oz" branding on the home and result screens
- "Buy me a coffee" button on the home screen (focus with ▼ then OK) — opens the developer's PayPal page in the browser

### v1.1.0 (25 Oct 2026)
- 10,000 questions: 1,000 per subject (was 200)
- Long answer text and long review rows are now trimmed with "…" instead of overflowing their tiles
- Fixed the Music button overlapping the question card on the review detail screen

### v1.0.3 (25 Oct 2026)
- On-screen Music On/Off button (top right, focus with ▲ then OK; MUTE key still works)
- Answer order shuffled every round

### v1.0.2 (25 Oct 2026)
- Choose round size: 10 / 20 / 30 / 50 / All
- "Review answers" summary after each round, with per-question detail (your answer, correct answer, explanation)
- Best score saved per round size

### v1.0.1 (25 Oct 2026)
- Physics: Year 12 SACE Stage 2 content only, knowledge/concept questions only (no calculations, no Year 10/11 content)

### v1.0.0 (25 Oct 2026)
- First release: 2,000 questions across 10 subjects, Years 1–12

## Roadmap

- More subjects and question packs over time

## License

MIT — free to use and share.
