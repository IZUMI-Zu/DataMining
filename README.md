# **AI Agent CLI – Personal Assistant Agent**

A terminal-based AI Agent built with **LangChain**, **DeepSeek V3**, and Google Workspace APIs.
This assistant can generate study or interview preparation plans, interact with Gmail, upload files to Google Drive, check weather, navigate with Google Maps, and search the web — all through a clean **TUI interface**.

## 🚀 **Features**

### **✓ Intelligent Plan Generation**

* Creates personalized study plans.
* Generates custom interview preparation outlines.
* Outputs can be stored directly in Google Drive.

### **✓ Email Automation**

* Sends emails using your Gmail account.
* Searches your inbox using keyword-based queries.
* Extracts summaries and relevant information from email threads.

### **✓ Google Drive Integration**

* Uploads generated files to Drive.
* Allows Drive-based workflows through the agent.

### **✓ Google Calendar**

* Can create calendar events with or without invited participants.
* Read and query calendar events within time ranges.

### **✓ Google Maps Integration**

* Search for places and points of interest.
* Geocoding and reverse geocoding.
* Directions with multiple travel modes (Drive, Walk, Bicycle, Transit).
* Nearby places search.

### **✓ Weather Information**

* Real-time weather updates for major cities worldwide.
* 3-day weather forecasts.
* Powered by QWeather API.

### **✓ Web Search**

* Real-time web search capabilities using Tavily API.
* Retrieve news and general information.

### **✓ TUI Interface**

* Simple and intuitive Text User Interface (TUI) experience using **Rich**.
* No web UI or additional desktop software needed.

### **✓ LLM Reasoning with DeepSeek**

* Integrated with LangChain’s agent framework.
* Uses DeepSeek V3 (or other compatible models) for high-performance reasoning.
* Dynamically calls tools based on user intent.

---

## 🛠 **Tech Stack**

| Component                 | Description              |
| ------------------------- | ------------------------ |
| **Python 3.10+**          | Main runtime             |
| **LangChain**             | Agent + Tools            |
| **DeepSeek V3**           | LLM model                |
| **Google Workspace APIs** | Gmail + Drive + Calendar |
| **Google Maps API**       | Location & Navigation    |
| **QWeather API**          | Weather Data             |
| **Tavily API**            | Web Search               |
| **OAuth 2.0**             | Authentication           |
| **Rich**                  | CLI styling              |

---

## 📦 **Installation**

### **1. Clone the Repository**

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

### **2. Install Dependencies**

We recommend using **[uv](https://github.com/astral-sh/uv)** for faster setup, but standard `pip` is also supported.

#### **Option A: Using uv (Recommended)**

```bash
# Install dependencies (creates .venv automatically)
uv sync
```

#### **Option B: Using standard pip**

```bash
# Create virtual environment
python3 -m venv venv
source venv/bin/activate       # macOS / Linux
venv\Scripts\activate          # Windows

# Install dependencies
pip install -r requirements.txt
```

---

## 🔐 **Google OAuth Setup (Required)**

This project uses **OAuth 2.0** to access Google services. You need to configure your Client ID and Client Secret in the `.env` file.

### **Steps:**

#### 1. Open Credential Creation Guide

Official Google guide:
[https://developers.google.com/workspace/guides/create-credentials](https://developers.google.com/workspace/guides/create-credentials)

#### 2. Configure OAuth Consent Screen

Required before you can create OAuth client credentials.

#### 3. Create OAuth Client ID

* Go to **APIs & Services > Credentials**.
* Click **Create Credentials > OAuth client ID**.
* Application type: **Desktop App**.
* Name it (e.g., "AI Agent CLI").

#### 4. Get Client ID and Client Secret

* Once created, you will see a popup with your **Client ID** and **Client Secret**.
* Copy these values.

#### 5. Configure Environment Variables

Open your `.env` file and paste the values:

```env
GOOGLE_OAUTH_CLIENT_ID=your-client-id.apps.googleusercontent.com
GOOGLE_OAUTH_CLIENT_SECRET=your-client-secret
```

---

## 🔑 **Environment Variables**

Create a `.env` file with the following variables:

```env
# DeepSeek API (for LLM)
DEEPSEEK_API_KEY=your_deepseek_api_key
DEEPSEEK_API_BASE=https://api.deepseek.com

# Google Cloud (OAuth)
GOOGLE_OAUTH_CLIENT_ID=your-client-id.apps.googleusercontent.com
GOOGLE_OAUTH_CLIENT_SECRET=your-client-secret

# Google Maps API (for location services)
GOOGLE_MAPS_API_KEY=your_google_maps_api_key

# Weather API (QWeather)
# Format: API_HOST,API_KEY or just API_KEY
WEATHER_API_KEY=your_qweather_api_key

# Web Search (Tavily)
TAVILY_API_KEY=your_tavily_api_key

```

See `.env.example` for a complete configuration template.

---

## 📁 **Project Structure**

```text
.
├── main.py                     # Entry point
├── pyproject.toml
├── README.md
├── requirements.txt
├── run.bat                     # Windows run script
├── run.ps1                     # PowerShell run script
├── src/
│   ├── agent/
│   │   ├── __init__.py
│   │   └── PersonalAssistantAgent.py
│   │
│   ├── config.py               # Configuration settings
│   │
│   ├── service/
│   │   ├── __init__.py
│   │   ├── GoogleService.py    # Gmail, Calendar, Drive
│   │   └── WeatherService.py   # Weather
│   │
└── tools/
       ├── __init__.py
       ├── AgentTools.py       # LangChain tools wrapper
       └── GoogleMapTools.py   # Google Maps tools
```

---

## ▶️ **Running the Application**

To start the CLI:

```bash
# Using standard python (ensure venv is activated)
python main.py

# OR using uv
uv run main.py
```

---

---

## 📜 **License**

MIT License or any license you choose.

---
