# image-caption-studio

---

📋 Table of Contents

- [Overview](#-overview)  
- [Demo Video](#-demo-video)  
- [Tech Stack](#-tech-stack)  
- [Features](#-features)  
- [Screenshots](#%EF%B8%8F-screenshots)  
- [Getting Started](#-getting-started)  
- [Developer Notes](#%E2%80%8D-developer-notes)  
- [Contributing](#-contributing)  
- [License](#-license)  
- [Copyright](#%EF%B8%8F-copyright)

---

## 🎯 Overview

✨ **Image Caption Studio** is a polished Generative AI web application built with Streamlit and the Qwen2.5-VL-7B vision-language model on Modal's serverless GPUs. It generates Short, Technical, and Human-friendly image captions, individually or all at once, with dynamic word limits for each style. A FastAPI backend powers a multi-pass refinement pipeline that guides every caption toward the requested length, while the clean two-column interface offers drag-and-drop uploads, instant image previews, and light and dark theme support. With automated backend deployment through GitHub Actions, Image Caption Studio brings a high-quality AI captioning experience straight to your browser.

---

## 🎥 Demo Video

> ⏳ Demo video is currently **In progress...** and will be linked here once available.

---

## 🛠 Tech Stack

- **Frontend:** Python (Streamlit) with custom HTML, CSS & JavaScript
- **Backend:** FastAPI with RESTful API endpoints
- **AI Model:** Qwen2.5-VL-7B-Instruct (4-bit NF4 quantization)
- **Libraries:** PyTorch, Hugging Face Transformers, bitsandbytes & Pillow
- **GPU Platform:** Modal (serverless NVIDIA A10G)
- **CI/CD:** GitHub Actions (automated backend deployment)
- **Hosting:** Streamlit Community Cloud (frontend), Modal (backend)

---

## ✨ Features

- 🖼️ **Image Upload & Preview**
Upload PNG, JPG, or JPEG images up to 20 MB by drag-and-drop or file browsing, with an instant preview.

- 📝 **Three Caption Styles**
Generate a concise Short caption, a detailed and objective Technical caption, or an engaging Human-friendly caption, individually or all together.

- 🎚️ **Adjustable Word Limits**
Control the target length of each style with sliders: Short (5 to 30 words), Technical (15 to 60 words), and Human-friendly (10 to 50 words).

- 🔁 **Multi-Pass Caption Refinement**
Captions that fall outside the target range are sent back to the model for correction, followed by text cleanup that removes hashtags, emojis, and incomplete endings.

- ⚡ **Smart Image Optimization**
Large images are scaled down proportionally, without cropping, before being sent to the model to reduce processing time and GPU memory use.

- 🌗 **Light & Dark Theme Support**
The interface detects the active Streamlit theme and adjusts its colors automatically.

- 🔄 **Clear Functionality**
Reset the image and captions in one click to start again.

---

## 🖼️ Screenshots

Below are complete interface screenshots from the Image Caption Studio website, covering the full workflow in both light and dark themes, including image upload, caption style selection, word limit controls, and the generated captions.

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/9a0b3b40-4f04-4469-9c87-2cc105892e9c" width="800"/></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/e60f53fa-df3d-48a3-963d-9c740c41ff50" width="800"/></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/084d09df-8166-4791-9dd1-fdd6fab312be" width="800"/></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/25acd667-97ec-4047-af2a-b04e2ee2fa3c" width="800"/></td>
  </tr>
</table>

> 🖼️ This gallery showcases the main interface and caption results for full visual context.

---

## 🚀 Getting Started

The quickest way to try the project is the [live website](https://image-caption-studio.streamlit.app/). To run your own copy, you need Python and a [Modal](https://modal.com/) account.

1. **Clone the Repository**  
   ```bash
   git clone https://github.com/prashanth-kumar-g/image-caption-studio.git
   cd image-caption-studio
   ```

2. **Deploy the Backend to Modal**  
   ```bash
   pip install modal fastapi pydantic
   modal setup
   modal deploy Modal/modal_app.py
   ```
   Copy the web URL shown after deployment.

3. **Add the Backend URL**  
   Create a file named `.streamlit/secrets.toml` with your URL. Do not commit this file.
   ```toml
   MODAL_API_URL = "https://your-modal-url.modal.run"
   ```

4. **Run the Frontend Locally**  
   ```bash
   pip install -r requirements.txt
   streamlit run app.py
   ```

5. **Or Visit the Live Website**  
   https://image-caption-studio.streamlit.app/

6. **Try It with Test Images**  
   View or download sample images from the [Hugging Face dataset](https://huggingface.co/datasets/prashanth-kumar-g/image-caption-studio), which contains the 108 test images used for testing and evaluating this Image Caption Studio project.
   - 📂 [All Test Images](https://huggingface.co/datasets/prashanth-kumar-g/image-caption-studio/tree/main/test_images)
   - 🌿 [Nature Images](https://huggingface.co/datasets/prashanth-kumar-g/image-caption-studio/tree/main/test_images/nature)
   - 🖼️ [Normal Images](https://huggingface.co/datasets/prashanth-kumar-g/image-caption-studio/tree/main/test_images/normal)
   - 🐾 [Wildlife Images](https://huggingface.co/datasets/prashanth-kumar-g/image-caption-studio/tree/main/test_images/wildlife)

> 💡 The live website needs no installation. The first request after a period of inactivity may take 30 to 90 seconds while the GPU server starts, and later requests are much faster.

---

## 🧑‍💻 Developer Notes

Developers can find more details here.

**Source Files:**
- `app.py` – Streamlit frontend: UI, image handling, theme detection, and API calls
- `Modal/modal_app.py` – Modal backend: model loading, API endpoints, and caption logic
- `.github/workflows/deploy.yml` – Deploys the backend to Modal on every push to `main`
- `.streamlit/config.toml` – Sets the 20 MB upload limit
- `.devcontainer/devcontainer.json` – Dev container setup for GitHub Codespaces
- `requirements.txt` – Frontend dependencies

**Architecture:**  
`Browser` → `Streamlit app` → `FastAPI on Modal` → `Qwen2.5-VL-7B-Instruct` → captions returned as JSON

**API Endpoints:**
- `GET /health` – Health check
- `POST /generate-captions` – Accepts `image` (Base64), `styles` (list), and `word_limits` (object)

**Caption Pipeline:**
1. Generate a caption using a style-specific prompt and temperature.
2. If the word count is more than 3 words away from the target, ask the model to rewrite it.
3. If it is still outside the range, run one final expand or shorten pass.
4. Clean the text, and trim it if it still exceeds the upper limit.

**Automated Deployment:**  
To use the GitHub Actions workflow in your fork, add `MODAL_TOKEN_ID` and `MODAL_TOKEN_SECRET` under repository secrets.

> ⚠️ End users do not need this section. This is for developers who wish to explore or customize the project.

---

## 🤝 Contributing

Contributions are welcome!

If you'd like to improve this Image Caption Studio website, fix bugs, or add new features:

- Fork the repository  
- Create a new branch for your changes  
- Submit a pull request with a clear explanation  

You can also open issues for suggestions or questions.  
Thank you for supporting this project!

---

## 📜 License

This project is licensed under the [CC BY-NC 4.0 License](LICENSE).  
You may use and modify this code for personal or educational purposes. See `LICENSE` for full details.

---

## ©️ Copyright

© 2025 Prashanth Kumar G. All rights reserved.  
Unauthorized commercial use or redistribution is prohibited without prior written consent.

---
