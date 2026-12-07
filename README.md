# 🛡️ FairScan: Hiring-Bias Audit for the Indian Context

FairScan audits hiring datasets and model outputs for unfair treatment of groups. It computes standard fairness metrics on a dataset you upload, uses Gemini to flag columns that may act as hidden proxies for caste, class or region in India, and estimates how much a data-augmentation fix could close the gap.

🏆 Built for the **Google Solution Challenge 2026** (selected among the Top 106 teams).

> 🚧 **Status of this repository:** it contains the Express/TypeScript backend (`server.ts`) and project configuration. The React frontend source folder (`src/`) is **not included**, so `npm run dev` starts the API but the web interface will not load from this repository alone.

---

## ✨ What the backend does

| Endpoint | What it does | How |
| --- | --- | --- |
| 📊 `POST /api/audit/analyze` | Fairness metrics for a dataset | Per-group approval rate and true-positive rate, **disparate impact ratio** (lowest ÷ highest approval rate), demographic parity gap, overall accuracy when a label column is given. Verdict uses the **four-fifths rule**: ratio < 0.8 = CRITICAL, < 0.9 = WARNING, otherwise PASS. |
| 🔍 `POST /api/audit/proxy-signals` | Flags proxy columns | **Gemini 2.5 Flash** with a strict JSON response schema sorts columns into four India-specific categories: 🗣️ vernacular / medium of instruction, 📍 geographic tier, 🎓 first-generation status, 📶 digital divide. Without an API key it falls back to keyword matching on column names. |
| 📄 `POST /api/lens/analyze-resume` | Explains bias risks in one resume | Gemini prompt that lists the ways an automated screener could penalise the candidate (pin code, college tier, gaps, language, etc.), with a fallback when no key is set. |
| 🔬 `POST /api/simulate` | "What-if" parity estimate | Splits rows into hard and easy tiers by distance from the decision threshold, then creates synthetic rows by mixing numeric features of advantaged and disadvantaged hard-tier rows (mixup with λ ~ Beta(0.2, 0.2)) and recomputes group approval rates. No model is retrained; the result is an estimate of how much the parity gap could close. |
| 🔴 `GET /api/monitor/stream` | Live event feed (Server-Sent Events) | Streams a real event each time an audit runs. **It also emits simulated demo events every 2 seconds** (random endpoints and flags) so the dashboard is never empty. |

## ⚠️ Limits

- There is **no CI/CD integration or GitHub Actions workflow** in this repository. The `/api/audit/analyze` verdict is designed so that a CI job *could* call it and fail the build on CRITICAL, but that script is not included.
- The live monitor is not connected to a real production model; apart from audit events it shows simulated traffic.
- The simulator estimates parity recovery on augmented data; it does not prove that a retrained model would behave the same way.
- Gemini outputs are model judgements, not legal findings.

## 🛠️ Tech Stack

- ⚙️ **Backend:** Node.js, Express, TypeScript (`tsx`)
- 🤖 **AI:** Google GenAI SDK (Gemini 2.5 Flash) with JSON response schemas
- 🔥 **Config:** Firebase project settings (`firebase-applet-config.json`, `firestore.rules`)
- 📁 **Data:** `sample_dataset.csv`, `synthetic_dynamic_test.csv`, and `generate_test_dataset.js` for synthetic test data

## 🚀 Running the backend

```bash
npm install --legacy-peer-deps   # react-simple-maps declares an older React peer
# create .env with your own key (never commit it)
echo "GEMINI_API_KEY=your_key_here" > .env
npm run dev        # starts the Express API on http://localhost:3000
```

Example request:

```bash
curl -X POST http://localhost:3000/api/audit/analyze \
  -H "Content-Type: application/json" \
  -d '{"dataset":[{"gender":"F","hired":1},{"gender":"M","hired":1},{"gender":"F","hired":0}],
       "sensitiveCol":"gender","predictionCol":"hired"}'
```

## 📄 License

MIT
