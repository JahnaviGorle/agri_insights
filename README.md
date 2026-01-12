# AgriPredict 🌾 - Market Insights Platform

AgriPredict is a modern web application that provides machine learning-powered **Price Prediction** and **Demand Forecasting** for agricultural commodities, specifically optimized for **Andhra Pradesh**.

## 🚀 Project Overview

The project consists of two main parts:
1.  **Backend**: A FastAPI server (Python) that serves ML models trained on historical agricultural data.
2.  **Frontend**: A responsive React dashboard (Vite + TypeScript) with a premium UI for user interaction.

---

## 🛠️ Prerequisites

Before you begin, ensure you have the following installed:
*   **Node.js**: v22 or higher (Highly recommended to use NVM)
*   **Python**: v3.8 to v3.11
*   **Git**

---

## 🐍 Backend Setup (Python)

The backend is located in the `backend/` directory. It uses FastAPI and Scikit-learn.

1.  **Navigate to the backend folder**:
    ```bash
    cd backend
    ```

2.  **Create and activate a virtual environment**:
    ```bash
    # Create environment
    python -m venv venv

    # Activate on Windows
    .\venv\Scripts\activate
    ```

3.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

4.  **Train the ML Models** (Optional but recommended for consistency):
    ```bash
    python train_models.py
    ```

5.  **Start the API Server**:
    ```bash
    python main.py
    ```
    *The API will be available at [http://localhost:8000](http://localhost:8000).*

---

## 💻 Frontend Setup (React)

The frontend is located in the project root.

1.  **Navigate to the project root**:
    ```bash
    cd ..
    ```

2.  **Ensure you are using Node v22**:
    ```bash
    nvm use 22.11.0
    ```

3.  **Install dependencies**:
    ```bash
    npm install
    ```

4.  **Start the development server**:
    ```bash
    npm run dev
    ```
    *The dashboard will be available at [http://localhost:8080](http://localhost:8080).*

---

## 📊 Features & regional Scope

*   **Region**: Exclusively optimized for **Andhra Pradesh**.
*   **Markets**: Banaganapalli, Alur, Kurnool, Adoni, Yemmiganur, Tuni, Nandyal, Chintapally, Rapur.
*   **Crop Groups**: Millet and Oilseeds.
*   **Units**: Prices are predicted in **₹/kg**.

---

## 🧪 Testing the Connection

Once both servers are running:
1.  Open [http://localhost:8080/dashboard](http://localhost:8080/dashboard).
2.  In the **Price Prediction** form, enter the crop details and click **"Predict Price"**.
3.  The frontend will call the FastAPI endpoint at `localhost:8000/predict_price` and display the result.

---

Made with ❤️ for the Agriculture sector.
