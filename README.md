# Local-LLM-Lab-with-Ollama-Python
This project demonstrates how to deploy and interact with a local Large Language Model (LLM) using Ollama, Mistral, and Python.
The goal was simple:
Run a local large language model on my own machine, connect Python to it, send prompts through an API, and generate responses completely locally.

For this project, I used Ollama to deploy the Mistral model and Python to communicate with the model through Ollama’s local API.

This was intentionally kept foundational. I wanted to understand the infrastructure layer first before moving into more advanced AI frameworks and automation tools later on.

Why I Built This

A lot of AI projects online skip straight to flashy interfaces and frameworks. I wanted to slow down and understand what’s actually happening underneath the hood first.

This project helped me understand:
Local model deployment
API communication
Python automation
Terminal workflows
Basic AI infrastructure
Environment troubleshooting

Everything in this lab runs locally on my machine.

No cloud AI platforms or external APIs were required.

Technologies Used

Python 3.14

Ollama

Mistral LLM

Python Requests Library

PowerShell

VS Code

Windows 11

Project Architecture
Python Script
     ↓
Requests Library
     ↓
Local Ollama API
     ↓
Mistral LLM
     ↓
Generated Response


# Build Process



1. Created the Project Directory

Commands used:

mkdir local-llm-ollama-python
cd local-llm-ollama-python

<img width="652" height="462" alt="Screenshot 2026-05-08 193135" src="https://github.com/user-attachments/assets/3d0749c8-6ccf-4c20-9dd9-13f9cdaf2dd0" />

2. Verified Python and pip

Before starting the AI setup, I verified that Python and pip were properly installed and accessible through PowerShell.

python --version
pip --version

<img width="649" height="137" alt="Screenshot 2026-05-08 193201" src="https://github.com/user-attachments/assets/141e1a29-065b-4858-96f7-0d0d8d22b3fb" />

3. Installed Ollama

Ollama was used to deploy and run the local language model.

ollama --version

<img width="650" height="661" alt="Screenshot 2026-05-08 210606" src="https://github.com/user-attachments/assets/bf27373c-3071-49b8-ba21-84bd7ee41a0a" />


4. Downloaded and Ran the Mistral Model

ollama run mistral

This downloaded the Mistral model locally and launched an interactive inference session directly in the terminal.

<img width="648" height="662" alt="Screenshot 2026-05-08 213137" src="https://github.com/user-attachments/assets/2a286011-ab66-4b22-a9fa-4d98450de680" />


5. Tested Local AI Inference

Once the model was running, I tested it directly through the terminal using a DNS-related prompt.

Example prompt:

Explain what DNS does in simple terms.

The model successfully generated a local response without using any cloud AI services.

<img width="652" height="309" alt="Screenshot 2026-05-08 213402" src="https://github.com/user-attachments/assets/8ebd2950-5587-4d30-8e54-de8e2d88ba76" />


6. Installed the Requests Library
pip install requests

The requests library was used to allow Python to communicate with Ollama’s local API.

7. Created the Python Script

File created:

ask_ollama.py

Python script:

import requests
import json

url = "http://localhost:11434/api/generate"

payload = {
    "model": "mistral",
    "prompt": "Explain what DHCP does in simple terms.",
    "stream": False
}

response = requests.post(url, json=payload)

data = response.json()

print(data["response"])
8. Connected Python to the Local LLM
python ask_ollama.py

The Python script successfully sent a prompt to the local Mistral model through Ollama’s API and returned a generated response in the terminal.

<img width="649" height="657" alt="Screenshot 2026-05-08 214532" src="https://github.com/user-attachments/assets/53e20810-025d-4b7a-9d64-3e8981ab22c1" />


Troubleshooting
PowerShell Directory Issue

At one point, PowerShell was trying to run the Python script from:

C:\WINDOWS\system32

instead of the actual project folder.

I fixed this by navigating to the correct directory:

cd C:\Users\izaia\local-llm-ollama-python

This was a good reminder that terminal navigation and working directories matter a lot during development.

Lessons Learned

This project gave me a much better understanding of how local AI environments actually function.

A few major takeaways:

Local LLMs can run completely offline on consumer hardware.

Ollama makes local model deployment much easier than expected.

Python can communicate directly with local AI models through REST APIs.

Infrastructure-first projects teach a stronger foundation than jumping straight into advanced frameworks.

Small projects become much more valuable when they’re fully understood and properly documented.

Future Improvements

In future versions of this project, I’d like to add:

Interactive CLI prompting

Multiple model support

Logging AI responses to files

Basic AI security testing

Simple local automation workflows

Final Outcome

This project successfully demonstrated:

Local AI deployment

Local inference validation

Python-to-LLM communication

API interaction using Python

Terminal-based AI workflows

Most importantly, it helped me build a stronger understanding of the infrastructure layer behind local AI systems before moving into more advanced tooling later on.
