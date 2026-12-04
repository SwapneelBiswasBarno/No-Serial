# Cholo Daktar Dekhai (NoSerial AI)

**Smart hospital wait times and easy doctor serials for everyone in Bangladesh — using simple Bangla SMS and optional web check-in, with zero new hospital hardware.**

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


**Zero backend logic, database schemas, API integrations, or AI/ML model implementations** are included in this Round 1 submission. All backend, database, SMS gateway, and ML components will be built and committed during the official **December 11 – December 20, 2026** 10-day remote build phase.

---

## What Is Included in This Static UI Mockup (`index.html`)

Open `index.html` in any browser (or via the live deployed link) to preview all 3 interactive views synced with in-memory dummy data:

1. **Patient Website (QR / Web):** Online check-in, symptom-to-room UI preview, live serial countdown, and automatic Bangla SMS preview.
2. **Ticket Counter (Normal Phone / Bangla SMS):** 10-second counter check-in for patients without internet or smartphones.
3. **Doctor Screen (Room 204):** Call Next Patient, 3:1 Fair Priority preview, Smart Snooze (+3 spots, up to 2×), and Bangla loudspeaker preview.

---

## Planned 10-Day Build Architecture

- **Database:** PostgreSQL / Supabase (`departments`, `tokens`, `notification_logs`)
- **Backend & Queue Engine:** 3:1 Weighted Priority, Smart Snooze (+3 spots, max 2×), outlier-clamped live wait smoothing
- **Real AI / ML:** Lightweight wait-time predictor (Random Forest / Gradient Boosting) + Bangla/Banglish symptom router
- **Alert Delivery:** Automated Bangla SMS alerts (~0.35 BDT/SMS) 15 minutes / 3 turns ahead

---

## AI & Third-Party Tools Disclosure 

- **Google Gemini:** Used for brainstorming, pitch deck structuring, and assisting with the Round 1 static HTML/CSS/JS UI mockup (`index.html`).
- **Tailwind CSS (v3.4.17 via CDN):** Utility-first CSS styling for the static UI mockup.
- **Google Fonts (Inter):** Web typography.
- **AI-Generated Visuals:** Two editorial illustrations used inside our Round 1 Pitch Deck slides were generated using AI image generation.

---

---

## License

This project is open-source under the **MIT License** — see the [LICENSE](LICENSE) file for details.
