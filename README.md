# VachanLoop · Jo bola. Jo samjha. Wahi mila.

A solo **voice-first** India hackathon proof of concept for informal workers. Turns spoken wage terms into a reviewed agreement, records self-reported work and payments, and calculates a discrepancy to review.

## Quick start

**Zero installation:** Open `index.html` in a current Chrome browser. Browsers may limit microphone support on `file://` pages; for more reliable speech recognition, serve with HTTP (localhost).

**With Python:**

```bash
python -m http.server 8080
```

Then open http://localhost:8080

**With Docker Compose:**

```bash
docker compose up --build
```

Then open http://localhost:8080

**With VS Code:** Install the Live Server extension, open `index.html` with Live Server.

No account, API key, backend, package install, or cloud service required.

## 2-minute live demo

1. On Home, tap **Load 6-day demo**. It loads 6 full working days at ₹700 and a single ₹3,000 payment, without forging confirmations.
2. Choose **Voice agreement**, consent to microphone use, and say: `Mujhe roz saat sau rupaye milenge, aath ghante kaam hai, Saturday ko payment hoga` or use **Sample ₹700 · 8h**. Tap **Read terms aloud**.
3. Optionally test **Correct to ₹900**, then restore ₹700 using the original sample; explain that numbers are parsed by a fixed table, not guessed by AI.
4. Open **Worker review**, hear summary, and tap **Worker: I confirm these terms**.
5. Open **Employer review**, choose **Accept** (a clearly labeled same-device demo; no identity verification).
6. Visit **Work log** and **Payments**, then **Summary**: ₹4,200 expected − ₹3,000 payment = **₹1,200 difference to review**.
7. Export a text summary or print to PDF. In noisy environments use the sample-phrase or manual typing fallbacks.

## Important constraints

- Designed as a **functional demo, not a production labor-contract or payment system**.
- Hindi (`hi-IN`) and Indian English (`en-IN`) voice recognition use the **browser Web Speech API**; mic works in supported browsers on localhost / HTTPS, often relying on a browser vendor's recognition service. Offline speech is **not** guaranteed.
- Speech recognition for Bhojpuri-influenced Hindi is not guaranteed. Important amounts must be reviewed and confirmed. Manual phrases always work.
- No ambient audio is recorded. No audio is saved; only recognized text and locally entered data are stored in browser `localStorage`.
- **All employer confirmations in the demo are simulated through a separate same-device screen.** No real employer login or authentication is implemented.
- Wage math is deliberately deterministic. Sample: 6 × ₹700 = ₹4,200, ₹3,000 payment = ₹1,200 difference. Separately paid advances are subtracted only once.
- Only full workdays are included in base demo totals. Additional overtime is excluded until fully specified and implemented; the UI labels it as such.
- No legal advice, verified attendance, official filing, or actual wage recovery is implied.

## Architecture

`index.html` contains the UI, fixed phrase parser, browser speech recognition and speech synthesis, state machine, localStorage persistence, ledger, and export logic. `Dockerfile` + `docker-compose.yml` provide a standalone containerized host.

## Security

Do **not** enter real Aadhaar numbers, contact numbers, or identifiable worker disputes. This is a prototype using fictional demo records. For production, use encrypted authenticated storage, consent audit trails, account separation, and reviewed legal guidance.

## Team and status

Solo hackathon prototype. Theme: **Livelihoods and small business**. GitHub repository and YouTube demo link must be created/uploaded by the participant.
