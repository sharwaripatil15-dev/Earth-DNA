# Earth-DNA
# 🌍 EarthDNA
### AI-Powered Digital Identity for Ecosystems

EarthDNA is an AI-powered environmental monitoring platform that creates a unique **digital identity** for forests, national parks, rivers, wetlands, and other ecosystems. By combining satellite imagery, AI-driven analysis, biodiversity monitoring, and blockchain verification, EarthDNA helps monitor ecosystem health, detect environmental threats, and preserve immutable ecological records.

---

## 📖 Overview

EarthDNA continuously analyzes ecosystem conditions using remote sensing data, computer vision, and machine learning. Every monitored ecosystem receives an **EarthDNA Profile**, which includes environmental indicators such as forest cover, biodiversity, carbon storage, water health, and risk assessments.

The generated profile is cryptographically hashed and stored on a blockchain, creating a tamper-proof environmental record that supports transparency and long-term conservation efforts.

---

# ✨ Features

## 🌍 Interactive Ecosystem Map

- Explore forests, rivers, wetlands, and protected areas.
- Select any ecosystem to view its EarthDNA profile.
- Color-coded ecosystem health:
  - 🟢 Healthy
  - 🟡 At Risk
  - 🔴 Critical

---

## 🧬 EarthDNA Profile Generation

Each selected ecosystem receives a unique digital profile containing:

- Forest Cover
- Water Bodies
- Vegetation Health
- Carbon Storage Estimate
- Biodiversity Score
- Human Activity Score
- Fire Risk
- Encroachment Risk

The profile is hashed and securely stored for future verification.

---

## 🤖 AI Change Detection

Analyze satellite imagery over time to detect environmental changes such as:

- Deforestation
- Illegal Mining
- Road Construction
- River Shrinkage
- Urban Expansion
- Burned Areas

Results are visualized using interactive heatmaps.

---

## 🐘 Wildlife Intelligence

Monitor biodiversity using camera-trap images and environmental audio.

Capabilities include:

- Species Detection
- Animal Counting
- Biodiversity Trend Analysis
- Missing Species Detection
- Chainsaw Detection
- Gunshot Detection

---

## 🔥 Threat Prediction

AI predicts future environmental risks including:

- Forest Fire Risk
- Illegal Logging Hotspots
- Water Scarcity
- Habitat Degradation

Risk levels are displayed directly on the map.

---

## 📊 EarthDNA Dashboard

Interactive dashboard displaying:

- 🌍 EarthDNA Health Score
- 🌱 Biodiversity Score
- 🌳 Carbon Storage Estimate
- 💧 Water Health
- ⚠️ Risk Level
- 📈 Historical Trends

---

## 🔗 Blockchain Verification

Each EarthDNA profile stores:

- Profile Hash
- Timestamp
- GPS Coordinates
- AI Confidence Score

Using blockchain ensures data integrity and prevents tampering.

---

## 🚨 Smart Alerts

Receive AI-generated environmental alerts such as:

- Forest cover reduced by 4.3%
- Possible illegal road detected
- Tiger sightings dropped by 40%
- High forest fire risk
- Water levels critically low

---

# 🏗️ System Architecture

```
Satellite Images
        │
        ▼
 AI Processing
(OpenCV + Deep Learning)
        │
        ▼
EarthDNA Profile Generation
        │
        ├────────► Blockchain
        │          (Immutable Record)
        │
        ▼
 Database
(MongoDB / Firebase)
        │
        ▼
 React Dashboard + Interactive Map
```

---

# 🛠️ Tech Stack

| Layer | Technology |
|--------|------------|
| Frontend | React.js |
| Styling | Tailwind CSS |
| Backend | FastAPI (Python) |
| AI/ML | OpenCV, PyTorch, TensorFlow |
| Maps | Leaflet / Mapbox |
| Database | MongoDB / Firebase |
| Blockchain | Polygon / Ethereum Testnet |

---

# 📂 Project Structure

```
EarthDNA/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── app/
│   ├── models/
│   ├── routes/
│   ├── ai/
│   └── main.py
│
├── blockchain/
│   ├── smart_contracts/
│   └── scripts/
│
├── datasets/
│
├── docs/
│
├── screenshots/
│
├── README.md
│
└── requirements.txt
```

---

# 🚀 Installation

## Clone the repository

```bash
git clone https://github.com/yourusername/EarthDNA.git
```

```bash
cd EarthDNA
```

---

## Backend Setup

```bash
cd backend

python -m venv venv
```

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run FastAPI

```bash
uvicorn main:app --reload
```

---

## Frontend Setup

```bash
cd frontend
```

Install packages

```bash
npm install
```

Start development server

```bash
npm run dev
```

---

# 📸 Future Enhancements

- Real-time satellite imagery integration
- Drone surveillance support
- IoT sensor integration
- Global ecosystem monitoring
- Carbon credit verification
- Government conservation portal
- Mobile application
- Multi-language support

---

# 🎯 Use Cases

- Forest Conservation
- Wildlife Monitoring
- Climate Change Analysis
- Disaster Prevention
- Environmental Research
- Government Agencies
- NGOs
- Carbon Credit Verification

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new feature branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Add new feature"
```

4. Push to your branch

```bash
git push origin feature-name
```

5. Open a Pull Request

---

# 📜 License

This project is licensed under the MIT License.

---

# 👩‍💻 Author

**Sharwari Patil**

Passionate about AI, Environmental Conservation, Computer Vision, and Intelligent Systems.

---

## ⭐ Support

If you found this project useful, please consider giving it a **⭐ Star** on GitHub to support future development.

Together, let's use AI to protect our planet. 🌍💚
