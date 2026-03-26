# 🚍 JoyRideAI: Data-Driven & Comfort-Oriented Smart Transit

JoyRideAI is an end-to-end transportation ecosystem developed during the Tech Istanbul Hackathon 2025. Using real data from the IBB Open Data Portal, it shifts the focus of traditional navigation from "fastest route" to "most comfortable and least crowded route."

## 💡 The Vision: Comfort over Speed
Instead of just asking how to get from point A to B quickly, JoyRideAI asks: "How can I get there with maximum comfort and minimum crowd?"

* **For Citizens:** Reduces travel stress by predicting station density and offering alternative routes.
* **For City Operators (IBB):** Anticipates the need for additional transit services before overcrowding occurs.

## ⚙️ Core Components
* **📲 Smart Mobile Assistant (React Native):** Allows passengers to check real-time crowd levels and choose comfort-oriented routes.
* **💻 Decision Support Web Dashboard (React.js):** A real-time monitoring panel for operators to manage station density and optimize dispatching.
![WhatsApp Image 2026-03-26 at 22 42 30 (1)](https://github.com/user-attachments/assets/630ca252-2b63-4579-ba27-eaef194bec22)
*Live tracking of active transit stations across Istanbul, highlighting high and low-density zones.*
![WhatsApp Image 2026-03-26 at 22 42 30](https://github.com/user-attachments/assets/d42d0820-5157-4e95-9167-af824fdc9ecf)
*Detailed station view showing real-time capacity, passenger counts, and AI-driven hourly density predictions (e.g., Zincirlikuyu Metrobüs).*


## 🤖 AI & Algorithm Depth
* **Density Prediction:** Trained on hourly passenger data, the ML models predict station occupancy with 99.83% accuracy.
  * *Algorithms used:* CatBoost (best performing model), LSTM, XGBoost, Random Forest, SVM, DNN.
* **Route Optimization:** Calculates the most logical path using real road distances via OSRM.
  * *Algorithms used:* Ant Colony Optimization (ACO) and Graph Theory.

## 🧰 Tech Stack
* **Data & AI:** Python (Pandas, Scikit-learn, CatBoost, TensorFlow)
* **Backend:** FastAPI, Uvicorn
* **Frontend (Web):** React.js, Tailwind CSS, Leaflet.js
* **Mobile:** React Native, Expo, React Navigation
