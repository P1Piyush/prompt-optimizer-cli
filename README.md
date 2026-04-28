# 🧠 Prompt Optimizer CLI

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9+-blue.svg" alt="Python Version">
  <img src="https://img.shields.io/badge/AI-Prompt%20Engineering-orange.svg" alt="AI Toolkit">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License">
</p>

A lightning-fast CLI tool designed to automatically rewrite and optimize system prompts for Large Language Models (LLMs) like Claude 3 and GPT-4.

## 🚀 Features
- **Heuristic Injection**: Automatically applies chain-of-thought triggers.
- **Context Compression**: Removes filler words to save tokens.
- **Role Assignment**: Infers and assigns optimal system roles based on task semantics.

## 📦 Installation
```bash
git clone https://github.com/P1Piyush/prompt-optimizer-cli.git
cd prompt-optimizer-cli
python3 optimizer.py "Write a script to fetch data"
```

## 💻 Usage
Simply pass your messy, unoptimized prompt to the CLI:
```bash
python3 optimizer.py "can you write a cool little python script to get some json from a website and then print it out"
```

## 🤝 Contributing
Contributions are welcome! Please open an issue or submit a Pull Request.
