# Health AI — Intelligent Healthcare Assistant

An AI-powered medical assistant built using the IBM Granite 3.2 2B Instruct language model to generate symptom-based health information and treatment suggestions.

## Overview

Health AI provides intelligent, accessible, and personalized medical support through a simple web interface. Users can enter symptoms and patient details to receive AI-generated health information, treatment suggestions, and conversational health support.

## Features

- **Disease Prediction** — Analyzes symptoms and suggests possible conditions
- **Treatment Plans** — Generates personalized remedy and treatment suggestions
- Prompt-based interaction using patient inputs such as medical condition, age, gender, and medical history

## Tech Stack

- **Model:** IBM Granite 3.2 2B Instruct
- **Inference:** Hugging Face Transformers, PyTorch
- **Interface:** Gradio
- **Runtime:** Google Colab

## How It Works

The app loads IBM Granite 3.2 2B Instruct via the Hugging Face Transformers library and runs inference through PyTorch. A Gradio interface exposes separate tabs for disease prediction and treatment-plan generation, so users can interact with the model directly in the browser.

## Running the Project

1. Open the notebook (`HealthAI.ipynb`) in Google Colab
2. Install the required libraries: `transformers`, `torch`, `gradio`
3. Run each cell in order
4. Launch the app with `app.launch(share=True)`
5. Use the generated link to interact with the assistant in your browser
