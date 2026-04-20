📸 Image to Caption AI (FastAPI + BLIP)
An AI-powered web API that converts images into natural language captions using Hugging Face Transformers and the BLIP image captioning model.
Built with FastAPI + PyTorch + Hugging Face Transformers.

🚀 Features
📷 Upload an image via API
🧠 AI generates caption describing the image
⚡ FastAPI backend (high performance)
🤖 Uses Salesforce/blip-image-captioning-base
🌐 CORS enabled for frontend integration
🔥 Easy to extend for LLM-based features

🏗️ Tech Stack
Python 🐍
FastAPI ⚡
Transformers (Hugging Face) 🤗
PyTorch 🔥
Pillow (PIL) 🖼️
BLIP Vision Model 👁️

📁 Project Structure
image_to_caption/
│
├── main.py              # FastAPI backend
├── requirements.txt     # Dependencies
├── .env                 # Environment variables
└── README.md            # Project documentation


📤 API Endpoint
POST /AI_assistant
Request
Form-data:
image → upload image file

📌 Model Used
🔹 Salesforce/blip-image-captioning-base
A lightweight vision-language model that generates captions for images.