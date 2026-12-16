# 🤖 AI Call Agent

## 📌 Project Overview

AI Call Agent is an AI-powered voice-based application built using Flask, Twilio, and Google Gemini AI. It enables automated voice interactions by connecting telephony services with an intelligent AI conversational system.

The application uses Gemini AI to generate intelligent responses, Twilio to handle voice calls, and ngrok to expose the local Flask server through a public URL for webhook communication.

## ✨ Key Features

- *AI-Powered Responses:* Uses Google Gemini AI to generate intelligent and context-aware responses.
- *Voice Call Integration:* Integrates Twilio to handle incoming and outgoing voice calls.
- *Automated Conversations:* Enables users to interact with an AI-powered voice agent.
- *Flask Backend:* Handles application logic and API/webhook requests.
- *Public Webhook Connectivity:* Uses ngrok to expose the local development server for Twilio integration.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Flask | Backend web framework |
| Twilio | Voice call integration |
| Google Gemini AI | AI-powered response generation |
| ngrok | Public URL and webhook connectivity |

## ⚙️ Installation and Setup

### 1. Clone the repository

bash
git clone https://github.com/sowmyaswargam/AI_Call_Agent.git


### 2. Navigate to the project directory

bash
cd AI_Call_Agent


### 3. Create a virtual environment

bash
python -m venv venv


### 4. Activate the virtual environment

bash
venv\Scripts\activate


### 5. Install dependencies

bash
pip install -r requirements.txt


### 6. Configure environment variables

Create a .env file and add your API credentials:

env
GEMINI_API_KEY=your_gemini_api_key
TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_PHONE_NUMBER=your_twilio_phone_number


Never upload your actual API keys or credentials to GitHub.

### 7. Run the application

Start your Flask application using the appropriate entry-point file.

For example:

bash
python app.py


### 8. Start ngrok

Expose your local Flask server using:

bash
ngrok http 5000


Configure the generated public URL in your Twilio webhook settings as required by your application.

## 🎯 Project Objective

The objective of this project is to build an intelligent voice-based AI assistant that automates phone conversations by combining telephony integration, backend development, and generative AI technologies.

## 👩‍💻 Author
 Swargam Sowmya
 
git clone https://github.com/sowmyaswargam/AI_Call_Agent.git
*Venkata Satya Sai Vijaya Lakshmi Bandaru*

GitHub: [Bandaruvijayalakshmi49](https://github.com/Bandaruvijayalakshmi49)
