# 🛒 Local-Grocery-Categorizer

A privacy-first, local NLP engine that transforms unstructured grocery lists into organized, categorized, and sorted reports using **Llama 3.2** and **Ollama**.

---

## 🌟 Project Overview
This project solves the "Digital Clutter" problem in household management. Instead of manually sorting through a messy list of items, this tool uses a locally-hosted Large Language Model (LLM) to perform semantic classification, alphabetical sorting, and structured formatting. 

**The Key Difference:** Because it runs via **Ollama**, no data ever leaves your machine. It is 100% private and requires no API keys.



---

## 🚀 How It Works
The workflow is a simple "Plug-and-Play" experience:
1. **Input:** Place your raw, unorganized items in `grocery_list.txt`.
2. **Process:** `categorizer.py` reads the file and sends the data to **Llama 3.2** with a strictly engineered system prompt.
3. **Output:** The LLM categorizes and sorts the items, saving the structured result into `categorized_grocery_list.txt`.

---

## 🛠️ Tech Stack
* **LLM Engine:** [Ollama](https://ollama.com/)
* **Model:** Llama 3.2 (1B or 3B)
* **Language:** Python 3.10+
* **Libraries:** `ollama`

---

## 🚦 Quick Start Guide

### 1. Prerequisites
Install [Ollama](https://ollama.com/) and pull the lightweight Llama 3.2 model:
```bash
ollama pull llama3.2# grocery-list-categorizer
```
An AI-powered local categorization engine that transforms unstructured text lists into organized, sorted, and structured inventory reports using Llama 3.2.

### 2. Setup
Clone this repository and install the Python dependency:
```bash
pip install ollama
```

### 3. Execution
1. **Prepare your list:** Create a file named grocery_list.txt in the project folder.

2. **Add items:** Enter your grocery items (e.g., Milk, Apples, Bread), listing one per line.

Run the script:

```bash
python categorizer.py
```

3. **View results:** Open categorized_grocery_list.txt to see your organized items.
