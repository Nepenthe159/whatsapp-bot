# WhatsApp Image Analysis Bot

A Python webhook bot built with Flask, Twilio, and NVIDIA's Llama 3.2 Vision model to analyze images sent via WhatsApp and return responses in chat.

## Features
- Receives incoming WhatsApp messages and media attachments via Twilio Webhook.
- Processes user-submitted images and sends them to NVIDIA's Llama 3.2 Vision API (meta/llama-3.2-11b-vision-instruct) for visual analysis.
- Replies directly on WhatsApp with the generated description or prompts the user to send an image.
- Loads API credentials from environment variables.

## Tech Stack
- Python 3.10+
- Flask
- Twilio WhatsApp API
- NVIDIA Llama 3.2 11B Vision Instruct
- Requests & Gunicorn

## Setup & Running
1. Clone the repository and install dependencies:
   git clone https://github.com/Nepenthe159/whatsapp-bot.git
   cd whatsapp-bot
   pip install -r requirements.txt

2. Set the required environment variable (NVIDIA_API_KEY) as shown in .env.example.

3. Run the application:
   python app.py

   For production:
   gunicorn app:app
