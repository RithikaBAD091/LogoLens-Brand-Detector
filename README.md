# LogoLens-Brand-Detector

---

## ⚙️ How It Works

1. User uploads an image or provides an image URL  
2. Image is converted into Base64 format  
3. Sent to Claude Vision API  
4. AI analyzes logos present in the image  
5. Results are displayed in structured format  

---

## 🧠 AI Prompt Logic

The system uses a structured prompt to extract:

- Brand name
- Category
- Confidence level
- Company details
- Tags and summary

---

## 🚀 How to Run Locally

1. Clone the repository
2. Open the project
3. Run the app:
- Open `index.html` in your browser

---

## 🔑 API Setup (Important)

This project uses **Claude Vision API**.

👉 Replace the API request with your own API key:

```js
headers: {
  "Content-Type": "application/json",
  "x-api-key": "YOUR_API_KEY"
}
