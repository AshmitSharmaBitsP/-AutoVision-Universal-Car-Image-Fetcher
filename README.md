🚗 AutoVision — Multimodal Car Image Fetching & Curation System

A no-API, multimodal data acquisition tool that automatically fetches, filters, and curates high-quality car images from multiple public web sources using a simple interactive UI.

Built to support computer vision dataset creation for automotive AI use cases such as classification, detection, and visual search.

To open project, click below 👇
https://colab.research.google.com/drive/1_5PxOrGbsYJYdYO_qknxfdscarchQXAG?usp=sharing


✨ Key Features

🔍 Query-driven image retrieval using car model names (e.g., Nissan GTR, BMW X5)

🌐 9+ public image sources with automatic fallback (no API keys required)

🎛️ Interactive UI (Gradio) with real-time controls

🧹 Automated low-quality image filtering

📦 Dataset-ready outputs for downstream ML pipelines

☁️ Runs fully on Google Colab (zero local setup)

🧠 Why This Project?

High-quality labeled image data is a major bottleneck in automotive computer vision.
This project solves a real B2B data engineering problem by enabling fast, repeatable, and scalable image collection without relying on paid APIs.

Use cases:

Automotive AI startups (visual inspection, listings, search)

CV model training (classification / detection)

Dataset bootstrapping for research & production

🛠️ Tech Stack

Language: Python

UI: Gradio

Web Scraping: Requests, BeautifulSoup

Image Processing: PIL (Pillow), NumPy

Runtime: Google Colab

📸 Application Preview

The interface allows users to:

Enter a car model name

Select the number of images

Enable auto-filtering

Fetch & download images instantly

(Live preview generated via Gradio share link in Colab)

🚀 Getting Started (Google Colab)
1️⃣ Open the Notebook

Upload or open AutoVision.ipynb (or your notebook file) in Google Colab.

2️⃣ Install Dependencies
pip install gradio requests beautifulsoup4 pillow numpy

3️⃣ Run the Notebook

Execute all cells to launch the Gradio interface.

You’ll see a public Gradio link like:

https://xxxx.gradio.live

🧪 Example Queries

Try searching:

Tesla Model 3

Porsche 911

BMW X5

Nissan GTR

Mercedes-Benz C-Class

📂 Output

Downloaded images are:

Automatically filtered

Deduplicated

Stored in structured folders

Ready to plug into PyTorch / TensorFlow CV pipelines

🔮 Future Enhancements

Duplicate detection using perceptual hashing

Image quality scoring with CV models

Class label auto-generation

Hugging Face dataset export

Multi-category (interior, exterior, damage)

👤 Author

Ashmit Sharma
Engineering Final Year Student
Interested in Multimodal AI, CV Systems, Data Platforms

GitHub: https://github.com/AshmitSharmaBitsP

📄 License

This project is for educational and research purposes.
Ensure compliance with source website terms before commercial use.
