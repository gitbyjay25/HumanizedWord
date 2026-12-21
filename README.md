# HumanizedWord — Context-Preserving AI Text Humanizer

**Transform AI-generated text into natural, human-like writing without losing the original meaning, facts, or context.**

HumanizedWord is an AI-powered text humanization platform designed to improve the fluency, readability, and naturalness of AI-generated content while preserving its original intent and essential information.

Unlike conventional text rewriters that may unintentionally alter facts, numbers, or named entities, HumanizedWord combines a fine-tuned Small Language Model (SLM) with a multi-dimensional context-preservation engine to produce reliable, context-aware transformations.

Built with an optimized inference pipeline, it supports CPU-based execution, multiple writing styles, real-time text comparison, and measurable preservation metrics.

---

## 🌟 Key Features

### 1. Fine-Tuned Small Language Model (SLM)

- Built on `Qwen/Qwen2.5-0.5B-Instruct`.
- Fine-tuned using Parameter-Efficient Fine-Tuning (PEFT) with LoRA adapters.
- Optimized for lightweight and efficient CPU inference.
- Designed to operate without requiring a dedicated GPU.
- Supports local model execution for improved control over text processing.

### 2. Five Native Writing Styles

Choose the writing style that best matches your requirements.

| Tone | Description |
|---|---|
| General | Balanced, natural, and conversational writing. |
| Academic | Formal, structured, and scholarly language. |
| Professional | Polished language for workplace and business communication. |
| Friendly | Warm, approachable, and engaging writing. |
| Casual | Relaxed, informal, and natural expression. |

### 3. P4 Context Preservation Engine

The core differentiator of HumanizedWord is its five-dimensional preservation framework.

The P4 engine evaluates the transformed output against the original input across five dimensions:

| Dimension | Technology / Method | Objective |
|---|---|---|
| Semantic Similarity | `all-MiniLM-L6-v2` | Maintain semantic similarity (target ≥ 0.85). |
| Named Entity Retention | spaCy `en_core_web_sm` | Preserve names, organizations, locations, and entities (target 1.0). |
| Keyword Locking | Custom keyword validation | Retain user-provided mandatory keywords (target 1.0). |
| Factual Consistency | Number and factual consistency checks | Minimize unintended changes to numbers and factual details. |
| Intent Alignment | Intent and modality comparison | Preserve the original purpose, tone of intent, and degree of certainty. |

**Why P4 matters:** Humanization should improve how something is written, not change what it actually says.

### 4. Real-Time Text Difference Viewer

- Token-level text comparison.
- Highlights inserted, deleted, and replaced words.
- Makes modifications transparent.
- Helps users verify changes between original and rewritten content.

### 5. Interactive Modern Interface

Built with Next.js 14 and Tailwind CSS.

- Modern dark-mode design system.
- Distraction-free text editing workspace.
- Interactive tone selection.
- Keyword-locking chips.
- Context-preservation score gauges.
- Original-versus-humanized text comparison.

---

## 🏗️ System Architecture

HumanizedWord follows a modular frontend-backend architecture.

```text
                 USER
                   |
                   v
          NEXT.JS FRONTEND
             (Port 3000)
                   |
                   v
             FASTAPI BACKEND
             (Port 8000)
                   |
          TEXT PROCESSING PIPELINE
                   |
          +--------+---------+
          |                  |
          v                  v
    FINE-TUNED SLM       P4 ENGINE
    Qwen 2.5 0.5B        VALIDATION
          |                  |
          v                  v
    HUMANIZED TEXT     PRESERVATION SCORES
          |                  |
          +--------+---------+
                   |
                   v
          FINAL VALIDATED OUTPUT
                   |
                   v
            NEXT.JS UI
```

### Core Processing Workflow

1. **Input:** User submits text and selects a preferred writing tone.
2. **Configuration:** User optionally provides keywords that must remain unchanged.
3. **Humanization:** The fine-tuned Qwen model generates a natural-language rewrite.
4. **Validation:** The P4 engine evaluates semantic similarity, entities, keywords, factual consistency, and intent alignment.
5. **Comparison:** The system generates a visual difference between the original and transformed text.
6. **Output:** The frontend displays the rewritten content and preservation metrics.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 14, React, Tailwind CSS |
| Backend | Python, FastAPI, Uvicorn |
| AI Model | Qwen2.5-0.5B-Instruct |
| Fine-Tuning | LoRA, PEFT |
| Deep Learning | PyTorch |
| Semantic Analysis | Sentence Transformers, all-MiniLM-L6-v2 |
| NLP / Entity Extraction | spaCy |
| Database | PostgreSQL, SQLAlchemy |
| Authentication | JWT |
| Testing | Pytest |
| Development | Git, GitHub, VS Code |

---

## 📁 Repository Structure

```text
HumanizeWord/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── routers/
│   │   ├── pipeline/
│   │   └── models/
│   │
│   ├── scripts/
│   │   ├── setup_venv.ps1
│   │   └── setup_venv.sh
│   │
│   ├── tests/
│   │
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   ├── components/
│   │   ├── store/
│   │   └── hooks/
│   │
│   ├── package.json
│   └── .env.example
│
├── kaggle_output/
│   └── output_qwen_0_5b/
│       └── final_adapter/
│
├── PROJECT_PROPOSAL_SYNOPSIS.md
└── README.md
```

---

## 🚀 Getting Started

Follow these instructions to run HumanizedWord locally.

### Prerequisites

Make sure the following tools are installed:

- Python 3.11
- Node.js 18 or later
- npm
- Git
- PostgreSQL 14+ (optional for local testing with mock/in-memory fixtures)

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/HumanizeWord.git

cd HumanizeWord
```

### 2. Backend Setup

**Windows (PowerShell)**

```powershell
cd backend

# Create the virtual environment
python -m venv .venv

# Activate environment
.\.venv\Scripts\Activate.ps1

# Install CPU-only PyTorch
pip install torch==2.4.1 --index-url https://download.pytorch.org/whl/cpu

# Install project dependencies
pip install -r requirements.txt
```

Alternatively, use the automated setup script:

```powershell
.\scripts\setup_venv.ps1
```

**Linux / macOS / WSL**

```bash
cd backend

python3 -m venv .venv

source .venv/bin/activate

pip install torch==2.4.1 --index-url https://download.pytorch.org/whl/cpu

pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create your backend environment file:

```bash
cp .env.example .env
```

Configure the required environment variables:

| Variable | Default | Purpose |
|---|---|---|
| DATABASE_URL | Local PostgreSQL URL | Database connection |
| JWT_SECRET | Random secret | JWT authentication |
| BACKEND_URL | `http://localhost:8000` | Backend URL |
| FRONTEND_URL | `http://localhost:3000` | Frontend URL |
| CORS_ORIGINS | `http://localhost:3000` | Allowed frontend origins |
| HW_BASE_MODEL | `Qwen/Qwen2.5-0.5B-Instruct` | Base language model |
| HW_ADAPTER_DIR | Local adapter directory | Fine-tuned LoRA weights |
| HW_PRELOAD_MODEL | `1` | Preload model at startup |
| HW_GUEST_LIMIT | `6` | Guest requests per hour |

The default configuration is intended for local CPU inference and guest testing.

### 4. Start the Backend Server

Make sure your virtual environment is activated.

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Backend services:

- API: http://localhost:8000
- Swagger Documentation: http://localhost:8000/docs
- Health Check: http://localhost:8000/api/health

### 5. Frontend Setup

Open a separate terminal:

```bash
cd frontend

# Install dependencies
npm install

# Configure frontend environment
cp .env.example .env.local

# Start development server
npm run dev
```

Open:

```text
http://localhost:3000
```

### 6. Run Automated Tests

Navigate to the backend directory:

```bash
cd backend

# Run complete test suite
pytest

# Run selected tests
pytest -v tests/test_health.py tests/test_auth.py tests/test_humanize.py
```

---

## 🧪 Context Preservation and Evaluation

HumanizedWord uses measurable validation criteria to assess the quality of generated text.

| Metric | Target |
|---|---:|
| Semantic Similarity | ≥ 0.85 |
| Named Entity Retention | 1.0 |
| Keyword Retention | 1.0 |
| Factual Consistency | Evaluated |
| Intent Alignment | Evaluated |

These are validation targets, not unconditional guarantees. Actual performance depends on the input text, model output, and validation pipeline.

---

## 🔐 Design Principles

HumanizedWord is built around four important principles:

- **Meaning over wording:** Improve sentence structure without changing the underlying message.
- **Context preservation:** Keep important entities, keywords, numbers, and intent intact.
- **Transparency:** Allow users to inspect exactly what changed through visual text comparison.
- **Efficiency:** Use a lightweight fine-tuned model designed for resource-conscious inference.

---

## 🔮 Future Enhancements

Potential directions for further development include:

- Advanced factual consistency verification using NLI models.
- Improved multilingual humanization.
- Adaptive tone selection based on writing context.
- Batch document processing.
- Document upload and export support.
- More advanced semantic and intent evaluation.
- Model quantization for faster and more memory-efficient inference.
- Detailed evaluation dashboards and performance analytics.

---

## 👥 Contributors & Team

**Graphic Era Hill University, Bhimtal Campus**  
Department of Computer Science & Engineering  
Academic Session: 2026–27

| Contributor | Profile |
|---|---|
| Jagdish Chandra Bhatt | [GitHub](https://github.com/gitbyjay25) |
| Saurabh Singh Bisht | [GitHub](https://github.com/Saurabhbisht07) |
| Rishant Bhatt | Contributor |
| Vijay Singh | Contributor |

**Faculty Guide:** Mr. Rahul Singh  
Assistant Professor, Department of Computer Science & Engineering

---

## 💡 Project Vision

HumanizedWord aims to make AI-assisted writing more natural, transparent, and reliable.

Rather than simply rewriting sentences, it focuses on preserving the information and intent behind every transformation.

**Better writing. Preserved meaning. Transparent transformations.**

---

<p align="center">
  <b>HumanizedWord — Making AI Writing More Natural, Without Losing Its Meaning.</b>
</p>
