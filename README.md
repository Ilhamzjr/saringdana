# SaringDana 🛡️

**Pause. Scan. Don't get scammed.**

SaringDana is an offline, explainable scam-shield agent for mobile-money, bank and e-wallet messages. Paste a suspicious SMS or WhatsApp message and it returns a 0–100 risk score, explains every signal it found, and gives the safest next step — in seconds, with no account, no API key and no data leaving the device.

**Live demo:** https://ilhamzjr.github.io/saringdana/

## The problem

Mobile-money fraud scripts are built on pressure: fake prizes, OTP requests, "account blocked" threats, look-alike links and advance fees. The victim usually has seconds to decide, often on a low-end phone, and generic advice ("be careful") does not tell them what in *this* message is dangerous.

## What it does

- **Message scanner** — checks 14 weighted scam signals (OTP/PIN requests, prize bait, advance fees, urgency, block threats, shortened and look-alike links, secrecy, guaranteed returns, wrong-transfer refunds, provider impersonation by personal number, and more).
- **Explainable verdict** — every point of the score is listed signal-by-signal. No black box, so users learn the pattern for next time.
- **Pre-transfer guard** — a checklist that scores the transfer itself (new recipient, rushing, name mismatch, credential request, large amount) before money moves.
- **Safe reply + report export** — one tap copies a firm, safe reply; another downloads a ready-to-send report for the provider.
- **On-device history** — recent scans stored only in `localStorage`.
- **Bilingual by design** — English UI with Indonesian scam phrasing in the rules, built for Nigeria's mobile-money users and Indonesia's e-wallet users alike.

## Why zero-cost matters

The whole product is one static `index.html`: no backend, no paid AI API, no database, no tracking. That means it can be hosted free forever, works offline after first load, costs nothing per scan, and can be forked by any community, school or agent network. Privacy is architectural, not a policy promise — messages are never transmitted.

## How it was built

Vanilla HTML/CSS/JavaScript in a single file, deployed on GitHub Pages. The "agent" is a transparent weighted-rule engine chosen deliberately over a remote LLM: deterministic, auditable, instant on cheap phones, and free to run at any scale. A future version can add an optional on-device model while keeping the explainable rule layer as the safety net.

## Try it in 20 seconds

1. Open the live demo.
2. Tap **🎁 Fake prize** or **🔑 OTP request**.
3. Read the score and the signal-by-signal explanation.
4. Tick the pre-transfer guard boxes to see the transfer risk change.

## Roadmap

- Hausa, Yoruba, Igbo and Bahasa Indonesia full UI
- Screenshot OCR so users can scan images of chats
- USSD / WhatsApp-bot front door for feature phones
- Provider reporting deep-links and community scam-number registry

## Builder

Built solo by **Ilham Hamdani** (Pemalang, Indonesia) for **Zura Hack: Beta Edition** — AI & agents / Fintech & payments / Social impact.
