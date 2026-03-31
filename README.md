# 🚀 AI-Powered Desktop Voice Assistant (J.A.R.V.I.S.)

> A smart desktop assistant that listens, understands, and executes voice commands using AI and speech processing.

---

# 📌 Overview

This project is an AI-powered desktop voice assistant inspired by J.A.R.V.I.S. that can listen to user commands, process them using speech recognition, and perform real-time actions like opening applications, answering queries, and automating tasks.

I built this project to explore **AI integration, speech processing, and real-time system interaction** in a desktop environment.

It is useful for anyone interested in **voice automation, productivity tools, and AI assistants**.

What makes it interesting:

* Real-time voice interaction
* Speech-to-text + text-to-speech pipeline
* Integration with system-level commands
* Interactive UI with visual feedback

---

# 🎥 Demo / Screenshots

## 🔹 Main Interface

<img width="1285" height="973" alt="Screenshot 2025-08-17 100227" src="https://github.com/user-attachments/assets/3c114baa-eeae-4731-b177-6b42960c99a5" />


## 🔹 Listening State

<img width="1286" height="976" alt="Screenshot 2025-08-17 100315" src="https://github.com/user-attachments/assets/2a41a95c-9e65-446b-8944-74cdb4189ebf" />

<img width="1286" height="967" alt="Screenshot 2025-08-17 100711" src="https://github.com/user-attachments/assets/79230b2c-eef7-4c74-821b-3c7ed896ca74" />


## 🔹 Recognizing Command

<img width="1273" height="969" alt="Screenshot 2025-08-17 100723" src="https://github.com/user-attachments/assets/8dd65abe-f1c6-45a7-8df2-bb5d1e66e78c" />



## 🔹 Command Execution (Terminal)

<img width="1717" height="945" alt="Screenshot 2025-08-17 101051" src="https://github.com/user-attachments/assets/c1e0c5ae-801c-486c-85cc-89a6e17596c3" />

<img width="1647" height="386" alt="Screenshot 2025-08-17 101113" src="https://github.com/user-attachments/assets/64462005-dac2-45ab-9999-59f1c3985df5" />


---

# ✨ Features

## Core Features

* Voice command recognition
* Text-to-speech response system
* Open applications (e.g., Notepad, Browser)
* Real-time interaction with user

## Advanced Features

* AI-powered responses using Gemini API
* Continuous listening mode
* Visual waveform animations
* Modular command handling system

---

# 🏗 Architecture

```mermaid
graph TD

User --> Microphone
Microphone --> Speech_Recognition
Speech_Recognition --> Command_Processor
Command_Processor --> System_Actions
Command_Processor --> AI_Model
AI_Model --> Response
Response --> Text_to_Speech
Text_to_Speech --> User
```

---

# 🔄 System Workflow

```mermaid
flowchart TD

User_Speaks --> Capture_Audio
Capture_Audio --> Convert_Text
Convert_Text --> Process_Command
Process_Command --> Execute_Action
Execute_Action --> Generate_Response
Generate_Response --> Speak_Output
```

---

# 🛠 Tech Stack

| Layer    | Technology                 |
| -------- | -------------------------- |
| Language | Python                     |
| Speech   | SpeechRecognition, pyttsx3 |
| AI       | Google Gemini API          |
| UI       | Custom Python UI           |

---

# 📂 Project Structure

```
JARVIS/

├── main.py
├── modules/
├── assets/
├── docs/
│   └── screenshots/
└── README.md
```

---

# ⚙️ Installation

### 1 Clone the repository

```
git clone https://github.com/harsh-verma-2004/AI-Powered-Desktop-Voice-Assistant-J.A.R.V.I.S.git
```

### 2 Navigate to project

```
cd AI-Powered-Desktop-Voice-Assistant-J.A.R.V.I.S
```

### 3 Install dependencies

```
pip install -r requirements.txt
```

### 4 Run the project

```
python main.py
```

---

# 📊 Performance Considerations

* Real-time processing optimized for low latency
* Efficient speech recognition handling
* Modular command execution for scalability
* Lightweight local execution

---

# 🗺 Roadmap

* Add more system commands
* Integrate web automation
* Improve AI conversational abilities
* Add GUI enhancements

---

# 👨‍💻 Author

Harsh Verma
GitHub: [https://github.com/harsh-verma-2004](https://github.com/harsh-verma-2004)

---

# ⭐ Support

If you like this project, consider giving it a star ⭐
