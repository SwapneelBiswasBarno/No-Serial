# Cholo Daktar Dekhai (NoSerial AI)

**Smart hospital wait times and easy doctor serials for everyone in Bangladesh — using simple Bangla SMS and optional web check-in, with zero new hospital hardware.**

- **Event:** Aethermind 2026 — National Innovation Challenge (BUCC)
- **Team Name:** Team No Serial
- **Team Code:** AM26-0387
- **Institution:** BRAC University
- **Track:** Medical & Healthcare
- **UN SDG Target:** SDG 3.8 (Universal Health Coverage) · Supporting: SDG 10.2 & 16.6

---

## Team Members

| Name | Role | Department | University |
| :--- | :--- | :--- | :--- |
| **Swapneel Biswas Barno** | Team Leader | CSE | BRAC University |
| **Farhan Ishrak Shuvro** | Member 2 | EEE | BRAC University |
| **Ayesha Zaman** | Member 3 | ECE | BRAC University |
| **MD. Fatin Ahamed** | Member 4 | CSE | BRAC University |

Primary Contact: `swapneel.biswas.barno@g.bracu.ac.bd`

---

## Round 1 Compliance Notice (Aethermind 2026 Section 5.3)

This repository was created on or after **November 25, 2026**. In strict compliance with **Aethermind 2026 Rulebook Section 5.3**, prior to **December 11, 2026 at 12:00 PM**, this repository contains **ONLY the static frontend UI mockup (`index.html`) using in-browser dummy data** and documentation.

**Zero backend logic, database schemas, API integrations, or AI/ML model implementations** are included in this Round 1 submission. All backend, database, SMS gateway, and ML components will be built and committed during the official **December 11 – December 20, 2026** 10-day remote build phase.

---

## What Is Included in This Static UI Mockup (`index.html`)

Open `index.html` in any browser (or via the live deployed link) to preview all 3 interactive views synced with in-memory dummy data:

1. **Patient Website (QR / Web):** Online check-in, symptom-to-room UI preview, live serial countdown, and automatic Bangla SMS preview.
2. **Ticket Counter (Normal Phone / Bangla SMS):** 10-second counter check-in for patients without internet or smartphones.
3. **Doctor Screen (Room 204):** Call Next Patient, 3:1 Fair Priority preview, Smart Snooze (+3 spots, up to 2×), and Bangla loudspeaker preview.

---

## Planned 10-Day Build Architecture (Dec 11 – Dec 20, 2026)

- **Database:** PostgreSQL / Supabase (`departments`, `tokens`, `notification_logs`)
- **Backend & Queue Engine:** 3:1 Weighted Priority, Smart Snooze (+3 spots, max 2×), outlier-clamped live wait smoothing
- **Real AI / ML:** Lightweight wait-time predictor (Random Forest / Gradient Boosting) + Bangla/Banglish symptom router
- **Alert Delivery:** Automated Bangla SMS alerts (~0.35 BDT/SMS) 15 minutes / 3 turns ahead

---

## AI & Third-Party Tools Disclosure (Aethermind 2026 Section 7.2)

In accordance with Section 7.2 of the Aethermind 2026 Official Rulebook, we disclose all AI tools, external libraries, and open-source resources used for Round 1:

- **Google Gemini:** Used for brainstorming, pitch deck structuring, and assisting with the Round 1 static HTML/CSS/JS UI mockup (`index.html`).
- **Tailwind CSS (v3.4.17 via CDN):** Utility-first CSS styling for the static UI mockup.
- **Google Fonts (Inter):** Web typography.
- **AI-Generated Visuals:** Two editorial illustrations used inside our Round 1 Pitch Deck slides were generated using AI image generation.

---

## Submission Links (Fill In Before Submitting)

- **Live Deployed Frontend Mockup:** `<paste your GitHub Pages or Vercel link here>`
- **Round 1 Pitch Deck (PDF on Google Drive):** `<paste your Google Drive PDF link here>`
- **3-Minute YouTube Video Pitch:** `<paste your YouTube link here>`

---

## License

This project is open-source under the **MIT License** — see the [LICENSE](LICENSE) file for details.
