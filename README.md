# 🛒 Kirana Voice Ordering Bot (AI-11)

> A Hinglish voice-note ordering assistant for neighbourhood kirana stores. A customer says *"do kilo aata aur ek Amul butter"*; the bot understands it, checks live stock in the shopkeeper's Google Sheet, confirms the total, and logs the order. No app training, no typing, no catalogue browsing.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Status](https://img.shields.io/badge/status-MVP-orange)
![License](https://img.shields.io/badge/license-MIT-green)
![Project](https://img.shields.io/badge/Deepavali%20Build%20Week-AI--11-purple)

---

## Table of Contents

1. [Problem Statement](#problem-statement)
2. [Solution Overview](#solution-overview)
3. [Key Features](#key-features)
4. [System Architecture](#system-architecture)
5. [Order Flow](#order-flow)
6. [Tech Stack](#tech-stack)
7. [Project Structure](#project-structure)
8. [Getting Started](#getting-started)
9. [Configuration](#configuration)
10. [Google Sheet Schema](#google-sheet-schema)
11. [Usage Example](#usage-example)
12. [Parsing Strategy and Edge Cases](#parsing-strategy-and-edge-cases)
13. [Testing](#testing)
14. [Stretch Goal: Daily Owner Summary](#stretch-goal-daily-owner-summary)
15. [Roadmap](#roadmap)
16. [Limitations](#limitations)
17. [Contributing](#contributing)
18. [License](#license)
19. [Author](#author)

---

## Problem Statement

Neighbourhood kirana owners and their regular customers already run a trusted, informal ordering loop over phone calls and WhatsApp voice notes. It works, but it breaks down at scale:

- The owner has to **listen to every voice note** and manually note down items.
- **Stock is tracked in the owner's head** or a notebook, so customers are told "available" and later "nahi hai".
- **Orders are never recorded**, so there is no data on what sells, what runs low, or who orders what.
- Customers speak naturally in **Hinglish** (Hindi and English mixed, with brand names like *Amul* and units like *kilo*, *packet*, *dozen*), which most ordering apps cannot handle.

**Who has this problem:** neighbourhood kirana owners and their regulars.

## Solution Overview

The Kirana Voice Ordering Bot turns a spoken Hinglish order into a structured, stock-checked, logged order, while keeping the shopkeeper's existing tool (a Google Sheet) as the single source of truth.

```
Voice note  →  Transcribe  →  Parse items  →  Match catalogue  →  Check stock  →  Confirm total  →  Log order
```

The shopkeeper does not need to learn new software. They maintain a Google Sheet; the bot reads from it and writes to it.

## Key Features

| Feature | Description |
|---|---|
| **Hinglish speech-to-text** | Transcribes voice notes that mix Hindi and English. |
| **Natural-language order parsing** | Extracts item, quantity and unit from free-form speech (*"do kilo aata aur ek Amul butter"*). |
| **Hindi number and unit understanding** | Handles *ek, do, teen, aadha, dedh, dhai*, *kilo, gram, litre, packet, dozen* and similar. |
| **Fuzzy catalogue matching** | Maps spoken names (*aata, atta, wheat flour*) to catalogue items despite spelling and accent variation. |
| **Live stock check** | Reads availability from the shopkeeper's Google Sheet in real time. |
| **Total calculation and confirmation** | Replies with an itemised bill and asks the customer to confirm before logging. |
| **Order logging** | Writes confirmed orders to an `Orders` tab and decrements stock. |
| **Graceful fallbacks** | Out-of-stock items, partial availability and unrecognised items are handled with clear replies. |
| **Daily owner summary** *(stretch)* | Top-selling items and low-stock alerts for the day. |

## System Architecture

```
┌────────────────┐      audio      ┌────────────────────────────────────┐
│  Customer App  │ ──────────────▶ │            Backend API             │
│  (web/mobile)  │ ◀────────────── │            (FastAPI)               │
└────────────────┘   reply/bill    │                                    │
                                   │  ┌──────────┐   ┌───────────────┐  │
                                   │  │   STT    │──▶│ Order Parser  │  │
                                   │  │ (Whisper)│   │ (LLM → JSON)  │  │
                                   │  └──────────┘   └───────┬───────┘  │
                                   │                         ▼          │
                                   │                ┌───────────────┐   │
                                   │                │ Catalogue     │   │
                                   │                │ Matcher       │   │
                                   │                └───────┬───────┘   │
                                   │                        ▼           │
                                   │                ┌───────────────┐   │
                                   │                │ Order Engine  │   │
                                   │                │ stock + total │   │
                                   │                └───────┬───────┘   │
                                   └────────────────────────┼───────────┘
                                                            ▼
                                            ┌──────────────────────────┐
                                            │  Google Sheets (via API) │
                                            │  Inventory │ Orders      │
                                            └──────────────────────────┘
```

**Design principle:** the channel is decoupled from the core logic. The web app is the first client, and WhatsApp and Telegram can be added later as thin adapters that call the same `/order` pipeline.

## Order Flow

1. **Capture:** the customer records a voice note in the app and submits it.
2. **Transcribe:** the audio is converted to Hinglish text.
3. **Parse:** an LLM converts the transcript into structured JSON (`item`, `quantity`, `unit`).
4. **Match:** each spoken item is fuzzy-matched to a row in the `Inventory` sheet.
5. **Validate stock:** requested quantity is compared with available stock.
6. **Quote:** the bot replies with the itemised total and flags anything unavailable.
7. **Confirm:** the customer confirms (or edits) the order.
8. **Log:** the order is appended to the `Orders` sheet and stock is updated.

## Tech Stack

The project is designed to run on a **fully free stack**.

| Layer | Choice | Notes |
|---|---|---|
| Language | Python 3.10+ | |
| API framework | FastAPI | Async, auto-generated docs at `/docs`. |
| Speech-to-text | Groq Whisper API (free tier) or `faster-whisper` (local) | Local option needs no key and no internet. |
| Order parsing | Gemini API (free tier) or a Groq-hosted LLM | Prompted to return strict JSON. |
| Fuzzy matching | `rapidfuzz` | Handles spelling and transliteration variants. |
| Data store | Google Sheets via `gspread` | Service-account authentication. |
| Frontend | Lightweight web app (HTML/JS, MediaRecorder API) | Records and uploads voice notes. |
| Config | `python-dotenv` | |
| Testing | `pytest` | |

> You can swap any provider without touching the rest of the pipeline; each lives behind a small interface in `app/services/`.

## Project Structure

```
Kirana-Voice-Agent/
├── app/
│   ├── main.py                 # FastAPI entry point
│   ├── config.py               # Environment and settings
│   ├── routes/
│   │   └── order.py            # POST /order, POST /order/confirm
│   ├── services/
│   │   ├── transcribe.py       # Speech-to-text
│   │   ├── parser.py           # Transcript → structured items
│   │   ├── matcher.py          # Fuzzy catalogue matching
│   │   ├── inventory.py        # Google Sheets read/write
│   │   └── order_engine.py     # Stock check, totals, logging
│   ├── models/
│   │   └── schemas.py          # Pydantic models
│   └── utils/
│       └── hinglish.py         # Number words, units, normalisation
├── web/                        # Voice-note recording client
├── tests/
│   ├── test_parser.py
│   ├── test_matcher.py
│   └── test_order_engine.py
├── scripts/
│   └── daily_summary.py        # Stretch goal
├── .env.example
├── requirements.txt
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10 or higher
- A Google account (for Sheets and a service account)
- Free API keys for your chosen STT and LLM providers

### 1. Clone and install

```bash
git clone https://github.com/sohampatil01-svg/Kirana-Voice-Agent.git
cd Kirana-Voice-Agent
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Set up Google Sheets access

1. Create a project in the [Google Cloud Console](https://console.cloud.google.com/) and enable the **Google Sheets API** and **Google Drive API**.
2. Create a **service account** and download its JSON key as `credentials.json`.
3. Create your shop's Google Sheet (see [schema](#google-sheet-schema)).
4. **Share the sheet** with the service account's email address (Editor access).

### 3. Configure environment

```bash
cp .env.example .env
```

Fill in the values described in [Configuration](#configuration).

### 4. Run

```bash
uvicorn app.main:app --reload
```

Open `http://localhost:8000` for the web client and `http://localhost:8000/docs` for the interactive API docs.

## Configuration

| Variable | Description | Example |
|---|---|---|
| `GOOGLE_CREDENTIALS_PATH` | Path to service-account JSON | `./credentials.json` |
| `SHEET_ID` | ID of the shopkeeper's Google Sheet | `1AbC...xyz` |
| `STT_PROVIDER` | `groq` or `local` | `groq` |
| `GROQ_API_KEY` | Groq API key (if using Groq) | `gsk_...` |
| `LLM_PROVIDER` | `gemini` or `groq` | `gemini` |
| `GEMINI_API_KEY` | Gemini API key (if using Gemini) | `AIza...` |
| `LOW_STOCK_THRESHOLD` | Default alert level | `5` |

Never commit `.env` or `credentials.json`. Both are listed in `.gitignore`.

## Google Sheet Schema

### `Inventory` tab

| item | aliases | unit | price_per_unit | stock |
|---|---|---|---|---|
| Aata (Wheat Flour) | aata, atta, wheat flour | kg | 45 | 40 |
| Amul Butter 100g | amul butter, butter | pack | 58 | 25 |
| Toor Dal | toor dal, arhar, tur dal | kg | 140 | 18 |

- `aliases` is a comma-separated list the owner can extend. This is the main lever for improving match accuracy.
- `unit` is the base selling unit (`kg`, `litre`, `pack`, `piece`).

### `Orders` tab

| order_id | timestamp | customer | items | quantities | total | status |
|---|---|---|---|---|---|---|
| ORD-0001 | 2026-11-05 18:42 | Ramesh | Aata; Amul Butter 100g | 2 kg; 1 pack | 148 | Confirmed |

## Usage Example

**Customer voice note:** *"Do kilo aata aur ek Amul butter"*

**Transcript:** `do kilo aata aur ek amul butter`

**Parsed:**

```json
{
  "items": [
    { "name": "aata",        "quantity": 2, "unit": "kg"   },
    { "name": "amul butter", "quantity": 1, "unit": "pack" }
  ]
}
```

**Bot reply:**

```
Aapka order:
• Aata (Wheat Flour)   2 kg  × ₹45  = ₹90
• Amul Butter 100g     1 pack × ₹58 = ₹58
-----------------------------------------
Total: ₹148

Confirm karein? (Yes / Edit)
```

**API call:**

```bash
curl -X POST http://localhost:8000/order \
  -F "audio=@sample_order.ogg" \
  -F "customer=Ramesh"
```

## Parsing Strategy and Edge Cases

Voice orders are messy. The pipeline is built to degrade gracefully instead of failing silently.

| Case | Example | Behaviour |
|---|---|---|
| Hindi number words | *"teen packet"*, *"aadha kilo"*, *"dedh kilo"* | Normalised to numeric quantities. |
| Spelling or accent variation | *atta / aata / ata* | Fuzzy match against `item` and `aliases`. |
| Unit missing | *"ek Amul butter"* | Falls back to the item's default unit. |
| Out of stock | Item stock is 0 | Item flagged; rest of order proceeds. |
| Partial stock | Wants 5 kg, 3 kg available | Bot offers the available quantity. |
| Ambiguous item | *"dal"* matches several rows | Bot asks which dal. |
| Unrecognised item | Not in inventory | Bot reports it and offers to notify the owner. |
| Low-confidence transcript | Noisy audio | Bot reads back what it understood and asks to re-record. |

The LLM is used **only to extract structure**. Prices, stock and totals are always computed from the sheet by deterministic code, never by the model.

## Testing

```bash
pytest -v
```

The test suite covers:

- Hinglish number and unit normalisation
- Parser output for a bank of sample transcripts
- Fuzzy matching accuracy against alias variations
- Order engine: totals, stock deduction, out-of-stock and partial-stock paths

## Stretch Goal: Daily Owner Summary

A scheduled script, `scripts/daily_summary.py`, reads the day's rows from the `Orders` tab and the current `Inventory`, then produces a short report for the shopkeeper:

```
📊 Daily Summary: 5 Nov 2026
Orders today: 14 | Revenue: ₹3,260

Top items
1. Aata (Wheat Flour): 22 kg
2. Amul Butter 100g: 18 packs
3. Toor Dal: 9 kg

⚠️ Low stock
• Amul Butter 100g: 3 left
• Toor Dal: 4 kg left
```

Run it manually or schedule it (cron or GitHub Actions) for closing time:

```bash
python scripts/daily_summary.py
```

## Roadmap

- [x] Voice note → structured order pipeline
- [x] Google Sheet stock check and order log
- [ ] Daily top-items and low-stock summary for the owner
- [ ] WhatsApp integration
- [ ] Telegram integration
- [ ] Regular-customer memory (*"wahi jo pichli baar liya tha"*)
- [ ] Support for Marathi and other regional languages
- [ ] Owner dashboard and sales analytics
- [ ] UPI payment link in the confirmation message

## Limitations

- Accuracy depends on audio quality and on the completeness of the `aliases` column.
- Free API tiers have rate limits, which is fine for a single store but not for high volume.
- Google Sheets is not a transactional database. Simultaneous orders could conflict, so this MVP targets one shop with low concurrency.
- Currently a single-shop deployment with no multi-tenant support.

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push and open a Pull Request

Please include tests for new parsing or matching logic and keep changes focused.

## License

Distributed under the MIT License. See `LICENSE` for details.

## Author

**Soham Patil**
GitHub: [@sohampatil01-svg](https://github.com/sohampatil01-svg)

Built for **Deepavali Build Week, Project AI-11**.


> 💡 **Build note:** the best insight on this project came from talking to a real kirana owner before writing code. Their vocabulary, brands and ordering habits shaped the alias list and edge cases above.
