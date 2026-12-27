# 🤟 SignBridge Live

**SignBridge Live** is an autonomous multimodal AI agent built for the **AI for Accessibility** track at the *AI for Humanity* hackathon.

## 🎯 Product Scope & Core Decisions
1. **Multimodal Sign & Emotion Translation:** Combines hand gesture recognition with facial expression analysis (pain, fear, calm, urgent) to translate sign language into natural English and Bangla.
2. **Autonomous Emergency Agent:** Automatically detects distress or medical emergencies from signs and facial cues, triggering an instant SMS/alert draft to a designated emergency contact.
3. **Privacy-First Architecture:** Camera frames are processed transiently in memory; no user images or personal data are permanently stored.
4. **Target Audience:** Designed for deaf, hard-of-hearing, and non-verbal individuals, with localized support for Bangla and English.

## 🛠️ Tech Stack
- **Frontend & UI:** Python, Streamlit
- **AI & Vision Engine:** Google Gemini 2.5 Flash (Multimodal)
- **Code & Product Review:** Prelint (GitHub PR Decision Review)

## 🚀 How to Run Locally
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Run the app:
   ```bash
   streamlit run app.py
   ```
3. Enter your Gemini API Key in the sidebar and capture/upload a frame to test.
