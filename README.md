# Ollama LLM Streamlit App 🚀

A lightweight Streamlit web application that allows users to interact with a **locally running Large Language Model (LLM)** using **Ollama**.  
This project demonstrates how to integrate a frontend UI with a locally hosted AI model for prompt-based text generation.

## Project Overview

This application provides a simple web interface where users can:
- Enter a text prompt
- Send the prompt to a local LLM running via Ollama
- Receive and display the generated response in real time

The project focuses on **local inference**, meaning no cloud APIs or paid services are required.

## Tech Stack

- **Python**
- **Streamlit** – for building the web UI
- **Ollama** – for running LLMs locally
- **Gemma 3 (270M)** – language model used for inference

## Features

- Clean and minimal Streamlit interface
- Text area for user prompts
- Button-based response generation
- Loading spinner during model inference
- Local LLM execution (no internet or API keys required)

## How It Works

1. Ollama runs a language model locally on `localhost:11434`
2. The Streamlit app connects to Ollama using the Python client
3. User input is sent as a chat message to the model
4. The model generates a response
5. The response is displayed in the UI

## Project Structure
ollama-streamlit-app/
│
├── app.py # Main Streamlit application
├── README.md # Project documentation
├── requirements.txt # Python dependencies

## Installation & Setup
1. Clone the repository
```bash
git clone https://github.com/your-username/ollama-streamlit-app.git
cd ollama-streamlit-app
```

2. Create and activate virtual environment (optional)
python -m venv venv
- Windows
```bash
venv\Scripts\activate
```
- macOS / Linux
```bash
source venv/bin/activate
```

3. Install dependencies
pip install -r requirements.txt

## Prerequisites
Make sure Ollama is installed and running.
Download and install Ollama from: https://ollama.com

Pull the required model:
```bash
ollama pull gemma3:270m
```

Start Ollama (if not already running):
```bash
ollama serve
```

## Run the Application
```bash
streamlit run app.py
```