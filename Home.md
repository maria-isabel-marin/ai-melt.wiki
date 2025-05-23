# Home

Welcome to the **AI-MELT** project Wiki! AI-MELT (Metaphor Field-Loop Theory) is a modular Python framework to detect, analyze and classify conceptual metaphors in Spanish texts. It implements the first step of the MELT pipeline—**primary metaphor identification**—and is designed to be extended into a full multi-step narrative analysis system.

---

## 📖 Project Overview

AI-MELT was conceived as part of the Ph.D. thesis  
> *“Can an AI-enabled system help us understand how cultural narratives are configured, and how do they prime social mobilization?”*  
by María Isabel Marín (University of Groningen), supervised by Prof. Dr. Pablo Valdivia.

At its core, AI-MELT uses pre-trained language models and rule-based components to:

1. **Preprocess** raw Spanish text into individual sentences.  
2. **Detect** metaphorical expressions (tokens, words and multi-word expressions).  
3. **Classify** each expression as *conventional* or *novel*, based on frequency heuristics.  
4. **Aggregate** expressions by scenario and regime (future steps).

This Wiki documents the current Step 1 implementation and describes how to install, configure and extend the codebase.

---

## 🚀 Key Features

- **Multi-model detection**  
  Leverages Hugging Face models (HiTZ/mdeberta, XLM-R, quantized LLaMA), Google Gemini, OpenAI GPT and Mistral via a unified `ModelManager`.  
- **Strict JSON/CSV CLI**  
  A command-line interface `ai-melt-step1` outputs results in JSON or CSV, with graceful fallback.  
- **.env-driven configuration**  
  API keys (GOOGLE_API_KEY, OPENAI_API_KEY) and model selections live in environment variables.  
- **Package-style layout**  
  Installable via `pip install -e .`, structured under `src/ai_melt_core` and `src/step_one_primary_metaphor` for clean imports and future API layers.

---

## 🎯 Getting Started

### Prerequisites

- Python 3.10+  
- Git  
- A Google API key with access to Gemini  
- An OpenAI API key with access to GPT-4.1-nano  
- (Optional) A Conda or virtual environment

### Quick Install

```bash
git clone https://github.com/your-username/ai-melt.git
cd ai-melt
python -m venv melt-env
source melt-env/bin/activate           # or melt-env\Scripts\activate on Windows
pip install -r requirements.txt
pip install -e .
``` 

### 🔧 Prepare your `.env`

Create a file named `.env` in the project root with:

```env
# API KEYS
GOOGLE_API_KEY=your_gemini_api_key
OPENAI_API_KEY=your_openai_api_key
``` 

### ▶️ Running the Pipeline

Detect metaphors in a Spanish text file and get JSON output:

```bash
ai-melt-step1 < resources/input.txt > output.json
``` 
Or export as CSV:

```bash
ai-melt-step1 --format csv --output metaphors.csv < resources/input.txt
```

Thank you for exploring AI-MELT!