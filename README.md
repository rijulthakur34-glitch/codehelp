# 🚀 CodeHelp - AI Coding Assistant

CodeHelp is an AI-powered coding assistant built using **Ollama**, **Gemma 4**, and **Gradio**. It provides programming assistance through a simple web interface while running entirely on your local machine.

---

## ✨ Features

- 🤖 Powered by Gemma 4 using Ollama
- 💻 Answers coding and programming questions
- 🌐 Simple Gradio web interface
- ⚡ Runs locally without requiring cloud APIs
- 🧠 Custom system prompt for coding assistance

---

## 🛠️ Tech Stack

- Python
- Ollama
- Gemma 4
- Gradio

---

## 📁 Project Structure

```text
CodeHelp/
│── app.py
│── modelfile
│── requirements.txt
│── README.md
│── .gitignore
```

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/CodeHelp.git
```

### 2. Navigate to the project

```bash
cd CodeHelp
```

### 3. Create a virtual environment

**macOS / Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🦙 Download Gemma 4

```bash
ollama pull gemma4
```

---

## 🏗️ Create the Custom Model

```bash
ollama create codehelp -f modelfile
```

---

## ▶️ Run the Model

```bash
ollama run codehelp
```

---

## 🚀 Launch the Application

```bash
python3 app.py
```

Open the Gradio URL displayed in your terminal.

---

## 📋 Requirements

- Python 3.10+
- Ollama installed
- Gemma 4 downloaded

---

## 👨‍💻 Author

**Rijul Thakur**

GitHub: https://github.com/rijulthakur34-glitch
