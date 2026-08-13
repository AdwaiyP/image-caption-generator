# AI Image Caption Generator

A simple and interactive web application that generates natural language captions for images using the **BLIP (Bootstrapping Language-Image Pre-training)** model from Salesforce.

Built with **Streamlit** and **Hugging Face Transformers**.

## Features

- Upload any image (JPG, PNG, JPEG)
- Instant AI-generated captions using the BLIP model
- Clean and user-friendly Streamlit interface
- Model is cached for faster subsequent predictions
- Runs completely locally (no external API required after model download)

## Demo

1. Upload an image
2. The app displays the image
3. AI generates a descriptive caption automatically

## Tech Stack

| Technology       | Purpose                          |
|------------------|----------------------------------|
| Streamlit        | Web interface                    |
| Hugging Face Transformers | BLIP model & processor     |
| PyTorch          | Model inference                  |
| Pillow (PIL)     | Image processing                 |
| Salesforce BLIP  | Pre-trained image captioning model |

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/AdwaiyP/image-caption-generator.git
cd image-caption-generator

python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt

streamlit run app.py

image-caption-generator/
├── app.py               # Main Streamlit application
├── requirements.txt     # Python dependencies
└── README.md
