# Multilingual Multi-Agent Prompt Injection

This repository contains the testbed and experimental code for researching cross-lingual (Hindi/Hinglish) self-replicating prompt injection in multi-agent LLM ecosystems.

## Setup
1. Clone this repo.
2. Install dependencies: `pip install -r requirements.txt`
3. Create a `.env` file and add: `GROQ_API_KEY=your_key_here`
4. Run the attack scripts in the `src/` folder.
5. Run `streamlit run main.py` to see the simulation.
6. Select the csv file you want to simulate.

## Experiments Conducted
- Baseline multi-hop propagation (English, Hindi, Hinglish)
- Hardened prompt defenses
- Obfuscation (Base64)
- Social Engineering (Authority)
- Translation Hijack (Roleplay)
- Polyglot Hijack (Bilingual)
