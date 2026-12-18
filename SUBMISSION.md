# SaringDana — submission package

- **Project:** SaringDana — Scam Shield for Mobile Money
- **Builder:** Ilham Hamdani, Pemalang, Indonesia (solo)
- **Live demo:** https://ilhamzjr.github.io/saringdana/
- **Repo:** https://github.com/Ilhamzjr/saringdana
- **Track:** AI & agents / Fintech & payments / Social impact
- **Cost to run:** $0 — one static file, no backend, no paid API, works offline, no data leaves the device.

## One-liner

Paste a suspicious mobile-money message; SaringDana scores the risk 0–100, explains every signal, and tells you the safest next step — privately, offline, for free.

## Write-up (paste into the submission form)

Mobile-money fraud runs on pressure: fake prizes, OTP requests, "account blocked" threats, look-alike links and advance fees. Victims get seconds to decide, often on low-end phones, and generic "be careful" advice never explains what is dangerous in the specific message in front of them.

SaringDana is an explainable scam-shield agent. Paste an SMS or WhatsApp message and it checks 14 weighted signals — OTP/PIN requests, prize bait, advance fees, urgency, block threats, shortened and look-alike links, secrecy, guaranteed returns, wrong-transfer refunds and provider impersonation — then returns a 0–100 risk score with a signal-by-signal explanation, safest next steps, a copyable safe reply and a downloadable provider report. A pre-transfer guard separately scores the payment itself (new recipient, rushing, name mismatch, credential request, amount) before money moves.

It is deliberately one static HTML file: no backend, no paid AI API, no account, no tracking. That makes it free to host forever, instant on cheap phones, usable offline, and private by architecture — messages never leave the device. The transparent rule engine is a feature, not a limitation: deterministic, auditable, and it teaches users the pattern for next time. English UI with Indonesian scam phrasing serves both Nigerian mobile-money users and Indonesian e-wallet users. Roadmap: Hausa/Yoruba/Igbo/Bahasa UI, screenshot OCR, USSD/WhatsApp front door for feature phones, and provider reporting deep-links.

## X post caption (attach the ≤2-minute demo video)

🛡️ I built SaringDana for #zurahack — paste a suspicious mobile-money message and it scores the scam risk 0–100, explains every signal, and tells you the safest next step. Offline, private, $0 to run.

Live: https://ilhamzjr.github.io/saringdana/
Code: https://github.com/Ilhamzjr/saringdana

@zura_hack #zurahack

## 90-second demo script (screen-record the live demo, speak over it)

1. **0:00–0:10** — "This is SaringDana, a scam shield for mobile money. It runs fully offline and costs zero to operate."
2. **0:10–0:35** — Tap **🎁 Fake prize**. "A classic prize scam: activation fee, OTP request, shortened link. SaringDana scores it 100 out of 100 — and explains every signal, no black box."
3. **0:35–0:55** — Scroll the signals and safest steps. "It tells you exactly what to do next, gives a safe reply to copy, and a report to send your provider."
4. **0:55–1:15** — Tap **✅ Legit receipt**. "A real receipt scores low, so it does not cry wolf." Then tick two pre-transfer guard boxes. "And before you send money, the guard scores the transfer itself."
5. **1:15–1:30** — "One static file. No account, no API, no data leaves your phone. Built solo in Pemalang, Indonesia, for Zura Hack. Pause, scan, don't get scammed."
