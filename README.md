<div align="center">

# 🌅 TEXT to JSON Converter
### Deterministic Structured Data Extraction Engine

[![Live Demo](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://text-json-converter.streamlit.app)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Google Gemini](https://img.shields.io/badge/Google%20GenAI-Gemini%203.5%20Flash--Lite-4285F4?logo=google&logoColor=white)](https://ai.google.dev/)
[![Pydantic](https://img.shields.io/badge/Schema-Pydantic%20Runtime-E92063?logo=pydantic&logoColor=white)](https://docs.pydantic.dev/)

**Transform chaotic, unstructured prose and batch documents into strictly validated JSON, CSV, and Excel datasets—with zero manual schema setup and built-in prompt injection defense.**

[🚀 Launch Live App](https://text-json-converter.streamlit.app) • [✨ Key Features](#-key-features) • [🏗️ Architecture](#-system-architecture) • [💻 Local Setup](#-local-setup)

</div>

---

## 📌 Overview

Unconstrained Large Language Models frequently emit conversational filler (*"Here is your JSON..."*), wrap outputs in Markdown backticks, or drift across field names—breaking automated downstream parsers (`json.loads()`).

**TEXT to JSON Converter** solves this using a **two-stage agentic extraction pipeline** powered by **Google Gemini 3.5 Flash-Lite** and **runtime Pydantic schema compilation**. Whether you paste a messy college circular, upload a batch of log files, or test adversarial jailbreak payloads, the engine guarantees deterministic, schema-enforced structured output.

---

## ✨ Key Features

* **🧠 AI Auto-Schema Discovery:** Automatically analyzes raw text context to infer 4–6 normalized `snake_case` keys and dynamically compiles a runtime Pydantic model via `pydantic.create_model()`.
* **🔒 Deterministic Output Enforcement:** Combines `response_mime_type="application/json"`, `response_schema`, zero-temperature decoding (`temperature=0.0`), and a client-side regex boundary sanitizer (`re.DOTALL`) to eliminate syntax failures.
* **🛡️ Prompt Injection Guardrail & Test Suite:** Isolates untrusted user text inside `<raw_input>` XML delimiters under strict negative system rules, paired with a one-click **Jailbreak Test Payload** to verify resilience against instruction hijacking.
* **⚡ Instant Auto-Convert & Caching:** Automatically converts pasted text in real time (toggleable) and caches repeat queries via `@st.cache_data` for sub-second responses.
* **📂 Multi-File Batch Ingestion:** Drag and drop multiple `.txt`, `.md`, `.csv`, or `.log` files simultaneously to generate a consolidated JSON array.
* **📊 Data Quality Completeness Score:** Evaluates the ratio of populated vs. empty/`null` fields on extracted records and flags sparse outputs.
* **📥 Multi-Format Exports:** One-click downloads in **JSON**, **CSV**, and **Excel (`.xlsx`)** formats powered by Pandas and OpenPyXL.
* **🎨 Anime Twilight UI:** Custom-styled dark twilight navy/slate interface with sunset amber-to-orange accents.

---

## 🏗️ System Architecture

```text
┌──────────────────────┐     ┌──────────────────────────┐     ┌──────────────────────────────┐
│  1. Input Ingestion  │────▶│  2. AI Schema Discovery  │────▶│  3. Constrained Extraction   │
│  • Paste / Auto-Run  │     │  • Gemini Flash-Lite     │     │  • Runtime Pydantic Model    │
│  • Multi-File Batch  │     │  • Infers 4–6 Clean Keys │     │  • <raw_input> XML Guardrail │
└──────────────────────┘     └──────────────────────────┘     └──────────────┬───────────────┘
                                                                             │
                                                                             ▼
                                                              ┌──────────────────────────────┐
                                                              │  4. Sanitize, Score & Export │
                                                              │  • Regex Boundary Extraction │
                                                              │  • Field Completeness (%)    │
                                                              │  • JSON / CSV / Excel (.xlsx)│
                                                              └──────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend & Caching** | [Streamlit](https://streamlit.io/) | Reactive UI, custom CSS styling, session state, `@st.cache_data` |
| **LLM Inference** | [Google GenAI SDK (`google-genai`)](https://pypi.org/project/google-genai/) | `gemini-3.5-flash-lite` structured output & key discovery |
| **Schema Validation** | [Pydantic](https://docs.pydantic.dev/) | Dynamic runtime schema compilation (`create_model`) |
| **Data & Exports** | [Pandas](https://pandas.pydata.org/) & [OpenPyXL](https://openpyxl.readthedocs.io/) | Tabular transformation and `.csv` / `.xlsx` serialization |

---

## 💻 Local Setup

### 1. Clone the Repository
```bash
git clone https://github.com/Vaibhav11-tech/text-to-json-converter.git
cd text-to-json-converter
```

### 2. Create & Activate a Virtual Environment
```bash
python -m venv venv
source venv/bin/activate        # Linux / macOS
# venv\Scripts\activate         # Windows
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Your Gemini API Key
Set `GEMINI_API_KEY` as an environment variable (or inside `.streamlit/secrets.toml`):
```bash
export GEMINI_API_KEY="your-actual-gemini-api-key"
```

### 5. Run the Application
```bash
streamlit run app.py
```

---

## ☁️ Streamlit Community Cloud Deployment

1. Push your code to the `main` branch on GitHub (`venv/` and `.streamlit/secrets.toml` are excluded via `.gitignore`).
2. Open [share.streamlit.io](https://share.streamlit.io) and connect **`Vaibhav11-tech/text-to-json-converter`** (`main` branch, `app.py`).
3. Add your API key under **Settings → Secrets**:
   ```toml
   GEMINI_API_KEY = "your-actual-gemini-api-key"
   ```

---

## 📁 Project Structure

```text
text-to-json-converter/
├── app.py              # Main Streamlit UI, auto-schema engine, XML guardrails & exporters
├── requirements.txt    # Python dependencies (streamlit, google-genai, pydantic, pandas, openpyxl)
├── .gitignore          # Excludes virtual environments, caches, and local secrets
└── README.md           # Project documentation
```

---
