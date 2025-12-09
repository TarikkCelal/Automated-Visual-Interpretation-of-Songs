# **Automated Visual Interpretation of Songs**

Thşs project is a multimodal application that simulates the neurological condition of synesthesia (seeing sound). Unlike traditional audio visualizers that just react to volume, this project uses a Large Language Model (LLM) to understand the emotional context of a song and generate artistic imagery.

# Example Output

This image example is created from the song Ceux Qui Rêvent by Pomme.

![Input audio image example](input_audio_image.png)

# How It Works

The system uses a Dual-Process Pipeline to analyze music:

**Audio Analysis (Physics):** Uses Librosa to extract BPM, structure (harmonic/percussive), spectral contrast, and color complexity.

**Semantic Analysis (Lyrics):** Uses OpenAI Whisper to transcribe the vocals and understand the story.

**The Bridge (Reasoning):** Uses Google Gemini to act as an Art Director. It synthesizes the physics + lyrics into a creative art prompt.

**Visual Generation:** Uses Stable Diffusion to generate the final high-fidelity image.

# Features

**Hybrid Input:** Works with YouTube Links or uploaded MP3 files.

**Intelligent Prompting:** Doesn't use simple if/else rules. It uses an LLM to reason about "Sadness," "Energy," and "Texture."

**Automatic Downloading:** Downloads the final artwork automatically.

**Robust Error Handling:** Includes retry logic for API limits and safety fallbacks.

# Installation & Usage

This project is designed to run in Google Colab (Free Tier T4 GPU recommended).

Open the notebook file (Audio_to_Image.ipynb) in Google Colab.

Get your Google Gemini API Key from Google AI Studio.

Paste your API key in the configuration cell.

Run the cells!

Code Snippet (Configuration)


# Libraries Used

**Librosa:** For signal processing and feature extraction.

**OpenAI Whisper:** For automatic speech recognition (lyrics).

**Google Generative AI:** The Gemini model for reasoning.

**Diffusers (Hugging Face):** For Stable Diffusion image generation.
