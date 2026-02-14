# 🚜 AgriSense (Farmap) - The Future of Precision Farming

AgriSense is an all-in-one ecosystem designed to empower farmers with AI-driven insights, real-time IoT monitoring, and a direct-to-market peer-to-peer platform.

---

## 📈 Business Model Overview

AgriSense operates as a **comprehensive Agri-Tech platform**, integrating hardware and software to solve critical agricultural challenges:

### 1. Value Proposition
*   **Precision Agriculture (IoT):** Real-time monitoring of soil moisture, temperature, humidity, and light intensity to optimize resource usage.
*   **AI Diagnostics:** Instant crop disease detection and soil-based crop recommendation to maximize yield.
*   **P2P Marketplace:** A decentralized marketplace for farmers to sell produce directly to buyers or other farmers, eliminating exploitative middlemen.
*   **Knowledge Community:** A localized forum for sharing expertise and staying updated with agricultural news.

### 2. Customer Segments
*   **Small/Large Scale Farmers:** Seeking to increase productivity and reduce costs.
*   **Agri-Sellers:** Local seed, fertilizer, and tool distributors.
*   **Government/NGOs:** Organizations focused on sustainable agriculture and food security.

### 3. Key Revenue Streams
*   **Marketplace Commission:** A small transaction fee on every P2P sale.
*   **IoT SaaS:** Subscription-based advanced analytics and automation features.
*   **Data Insights:** Providing anonymized regional crop health data to agricultural researchers and insurance companies.

---

## 🚀 Getting Started (Setup Guide)

Follow these steps to run the AgriSense ecosystem on your local machine.

### 📋 Prerequisites
Ensure you have the following installed:
*   **Node.js** (v18 or higher)
*   **Python 3.8+**
*   **MongoDB** (Community Edition)
*   **pip3** (Python package manager)

### 🛠️ Step 1: Clone and Dependencies
The project consists of multiple interconnected services. Run the setup script to install all dependencies automatically:

```bash
# In the root Hackathon directory
chmod +x setup.sh
./setup.sh
```

*Note: This will install dependencies for the backend, frontend, model server, and IoT simulators.*

### 📦 Step 2: Database Setup
Ensure MongoDB is running locally on the default port `27017`.

```bash
# MacOS (Homebrew)
brew services start mongodb-community
```

### 🧠 Step 3: Start the Backend Services
Open four separate terminal windows and run each service:

#### Terminal 1: Core Backend (API & Business Logic)
```bash
cd farmap-backend
npm run dev
```

#### Terminal 2: AI Model Server (Disease & Crop Prediction)
```bash
cd model-server
uvicorn app:app --reload
```

#### Terminal 3: IoT NodeMCU Server (Hardware Interface)
```bash
cd nodemcu-server
uvicorn app:app --reload --port 8001
```

#### Terminal 4: Frontend Application (User Interface)
```bash
cd frontend
npm run dev
```

---

## 🛠️ Components & Technologies
*   **Frontend:** React.js, Vite, Chart.js, Three.js (3D Visualization).
*   **Backend:** Node.js, Express, MongoDB, MQTT (for IoT).
*   **Machine Learning:** Python (FastAPI), TensorFlow/Keras (Disease Classification).
*   **IoT Simulation:** Node.js MQTT publisher script (`simulate_sensors.js`).

---

## 🗺️ Project Structure
*   `/farmap-backend`: Main API, authentication, and marketplace logic.
*   `/frontend`: User dashboard, community forum, and seller portal.
*   `/model-server`: AI engine for disease detection and crop advice.
*   `/nodemcu-server`: Backend for handling live IoT sensor streams.
*   `/simulate_sensors.js`: A script to simulate real-time sensor data for testing.

---
**Developed for the Hackathon - Empowering Farmers, one byte at a time.** 🌾
