# 🏗️ System Architecture - Khetastra AI

## 📊 Complete System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     KHETASTRA AI SYSTEM                          │
└─────────────────────────────────────────────────────────────────┘

┌──────────────────┐         ┌──────────────────┐         ┌──────────────────┐
│                  │         │                  │         │                  │
│  React Frontend  │◄───────►│   FastAPI Server │◄───────►│   ML Models      │
│  (Port 8080)     │  HTTP   │   (Port 8000)    │  Load   │   (.pkl files)   │
│                  │  JSON   │                  │  Predict│                  │
└──────────────────┘         └──────────────────┘         └──────────────────┘
        │                             │                            │
        │                             │                            │
        ▼                             ▼                            ▼
   User Interface            REST API Endpoints           Trained Models
   - Input forms             - /predict/crop              - crop_model.pkl
   - Results display         - /predict/weather           - weather_temp_model.pkl
   - Multilingual            - /health                    - weather_rain_model.pkl
                             - /models/info               - Scalers
```

---

## 🔄 Data Flow

### 1. Training Phase (One-time Setup)

```
┌─────────────┐
│ Raw Data    │
│ Generation  │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ CSV Files   │
│ - crop_data │
│ - weather   │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Data        │
│ Processing  │
│ - Clean     │
│ - Split     │
│ - Scale     │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Model       │
│ Training    │
│ - Fit       │
│ - Evaluate  │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Save Models │
│ - .pkl files│
│ - Metadata  │
└─────────────┘
```

### 2. Prediction Phase (Real-time)

```
┌─────────────┐
│ User Input  │
│ (React Form)│
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ HTTP POST   │
│ Request     │
│ (JSON)      │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ FastAPI     │
│ Endpoint    │
│ - Validate  │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Load Model  │
│ & Scaler    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Scale Input │
│ Features    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ ML Model    │
│ Prediction  │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Format      │
│ Response    │
│ (JSON)      │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Display     │
│ Results     │
│ (React UI)  │
└─────────────┘
```

---

## 🧩 Component Breakdown

### Frontend Layer (React)

```
┌─────────────────────────────────────────┐
│         React Application               │
├─────────────────────────────────────────┤
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  Pages                          │   │
│  │  - CropRecommendation.tsx       │   │
│  │  - MarketPrices.tsx             │   │
│  │  - DiseaseDetection.tsx         │   │
│  └─────────────────────────────────┘   │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  Services                       │   │
│  │  - mlApi.ts ◄─────────────────┐ │   │
│  │    • predictCrop()            │ │   │
│  │    • predictWeather()         │ │   │
│  │    • checkHealth()            │ │   │
│  └───────────────────────────────┼─┘   │
│                                  │     │
│  ┌──────────────────────────────┼──┐  │
│  │  Components                  │  │  │
│  │  - AppLayout                 │  │  │
│  │  - LoadingSpinner            │  │  │
│  │  - UI Components             │  │  │
│  └──────────────────────────────┼──┘  │
│                                  │     │
└──────────────────────────────────┼─────┘
                                   │
                                   │ HTTP
                                   ▼
```

### Backend Layer (Python)

```
┌─────────────────────────────────────────┐
│         FastAPI Server                  │
├─────────────────────────────────────────┤
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  Endpoints                      │   │
│  │  - POST /predict/crop           │   │
│  │  - POST /predict/weather        │   │
│  │  - GET /health                  │   │
│  │  - GET /models/info             │   │
│  └─────────────────────────────────┘   │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  Request Models (Pydantic)      │   │
│  │  - CropPredictionRequest        │   │
│  │  - WeatherPredictionRequest     │   │
│  └─────────────────────────────────┘   │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  Response Models                │   │
│  │  - CropPredictionResponse       │   │
│  │  - WeatherPredictionResponse    │   │
│  └─────────────────────────────────┘   │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  Model Loading                  │   │
│  │  - joblib.load()                │   │
│  │  - Load scalers                 │   │
│  │  - Load metadata                │   │
│  └─────────────────────────────────┘   │
│                                         │
└─────────────────────────────────────────┘
                    │
                    │ Load
                    ▼
```

### ML Layer (Models)

```
┌─────────────────────────────────────────┐
│         Trained Models                  │
├─────────────────────────────────────────┤
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  Crop Recommendation            │   │
│  │  - crop_model.pkl               │   │
│  │  - crop_scaler.pkl              │   │
│  │  - Algorithm: Random Forest     │   │
│  │  - Accuracy: 85-90%             │   │
│  └─────────────────────────────────┘   │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  Weather Prediction             │   │
│  │  - weather_temp_model.pkl       │   │
│  │  - weather_rain_model.pkl       │   │
│  │  - weather_scaler.pkl           │   │
│  │  - Algorithm: Random Forest     │   │
│  │  - MAE: 2-3°C, 10-15mm          │   │
│  └─────────────────────────────────┘   │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  Metadata                       │   │
│  │  - crop_model_metadata.json     │   │
│  │  - weather_model_metadata.json  │   │
│  └─────────────────────────────────┘   │
│                                         │
└─────────────────────────────────────────┘
```

---

## 🔐 API Request/Response Flow

### Crop Prediction Example

```
┌──────────────────────────────────────────────────────────────┐
│ 1. USER INPUT (React Form)                                   │
├──────────────────────────────────────────────────────────────┤
│   Temperature: 28°C                                          │
│   Rainfall: 200mm                                            │
│   pH: 6.5                                                    │
│   Humidity: 80%                                              │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│ 2. HTTP REQUEST                                              │
├──────────────────────────────────────────────────────────────┤
│   POST http://localhost:8000/predict/crop                    │
│   Content-Type: application/json                             │
│                                                              │
│   {                                                          │
│     "temperature": 28.0,                                     │
│     "rainfall": 200.0,                                       │
│     "ph": 6.5,                                               │
│     "humidity": 80.0                                         │
│   }                                                          │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│ 3. API PROCESSING                                            │
├──────────────────────────────────────────────────────────────┤
│   a. Validate input                                          │
│   b. Load crop_model.pkl                                     │
│   c. Load crop_scaler.pkl                                    │
│   d. Scale features: [28, 200, 6.5, 80] → [0.6, 0.7, ...]  │
│   e. Predict: model.predict_proba(scaled_features)          │
│   f. Get top 3 crops with confidence                         │
│   g. Format response                                         │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│ 4. HTTP RESPONSE                                             │
├──────────────────────────────────────────────────────────────┤
│   Status: 200 OK                                             │
│   Content-Type: application/json                             │
│                                                              │
│   {                                                          │
│     "recommendations": [                                     │
│       {"crop": "Rice", "confidence": 85.3},                  │
│       {"crop": "Sugarcane", "confidence": 78.1},             │
│       {"crop": "Maize", "confidence": 65.2}                  │
│     ],                                                       │
│     "input_conditions": {                                    │
│       "temperature": 28.0,                                   │
│       "rainfall": 200.0,                                     │
│       "ph": 6.5,                                             │
│       "humidity": 80.0                                       │
│     }                                                        │
│   }                                                          │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│ 5. UI DISPLAY (React)                                        │
├──────────────────────────────────────────────────────────────┤
│   ┌────────────────────────────────────────────────┐        │
│   │ Recommended Crops:                             │        │
│   │                                                │        │
│   │ 🌾 Rice - 85.3% confidence                     │        │
│   │ 🌱 Sugarcane - 78.1% confidence                │        │
│   │ 🌽 Maize - 65.2% confidence                    │        │
│   └────────────────────────────────────────────────┘        │
└──────────────────────────────────────────────────────────────┘
```

---

## 🗂️ Database Schema (Future Enhancement)

```
┌─────────────────────────────────────────┐
│         Users Table                     │
├─────────────────────────────────────────┤
│ id (PK)                                 │
│ name                                    │
│ phone                                   │
│ location                                │
│ language                                │
│ created_at                              │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│         Predictions Table               │
├─────────────────────────────────────────┤
│ id (PK)                                 │
│ user_id (FK)                            │
│ prediction_type                         │
│ input_data (JSON)                       │
│ output_data (JSON)                      │
│ confidence                              │
│ created_at                              │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│         Feedback Table                  │
├─────────────────────────────────────────┤
│ id (PK)                                 │
│ prediction_id (FK)                      │
│ was_accurate (boolean)                  │
│ actual_result                           │
│ comments                                │
│ created_at                              │
└─────────────────────────────────────────┘
```

---

## 🚀 Deployment Architecture (Future)

```
┌─────────────────────────────────────────────────────────────┐
│                     PRODUCTION SYSTEM                        │
└─────────────────────────────────────────────────────────────┘

┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│              │         │              │         │              │
│  Mobile App  │         │   Web App    │         │   SMS/USSD   │
│  (React      │         │   (React)    │         │   Gateway    │
│   Native)    │         │              │         │              │
└──────┬───────┘         └──────┬───────┘         └──────┬───────┘
       │                        │                        │
       └────────────────────────┼────────────────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │   Load Balancer       │
                    │   (Nginx/AWS ALB)     │
                    └───────────┬───────────┘
                                │
                ┌───────────────┼───────────────┐
                │               │               │
                ▼               ▼               ▼
        ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
        │  API Server  │ │  API Server  │ │  API Server  │
        │  Instance 1  │ │  Instance 2  │ │  Instance 3  │
        └──────┬───────┘ └──────┬───────┘ └──────┬───────┘
               │                │                │
               └────────────────┼────────────────┘
                                │
                ┌───────────────┼───────────────┐
                │               │               │
                ▼               ▼               ▼
        ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
        │  ML Models   │ │  Database    │ │  Cache       │
        │  (S3/EFS)    │ │  (PostgreSQL)│ │  (Redis)     │
        └──────────────┘ └──────────────┘ └──────────────┘
```

---

## 📊 Performance Metrics

### Current System (Development)

```
┌─────────────────────────────────────────┐
│         Performance Metrics             │
├─────────────────────────────────────────┤
│                                         │
│  Model Loading Time:     ~500ms         │
│  Prediction Time:        <10ms          │
│  API Response Time:      ~50ms          │
│  Model Size:             ~5MB           │
│  Memory Usage:           ~200MB         │
│  Concurrent Requests:    10-20          │
│                                         │
└─────────────────────────────────────────┘
```

### Target System (Production)

```
┌─────────────────────────────────────────┐
│         Target Metrics                  │
├─────────────────────────────────────────┤
│                                         │
│  API Response Time:      <100ms         │
│  Throughput:             1000 req/sec   │
│  Availability:           99.9%          │
│  Model Accuracy:         >90%           │
│  Cache Hit Rate:         >80%           │
│                                         │
└─────────────────────────────────────────┘
```

---

## 🔄 CI/CD Pipeline (Future)

```
┌─────────────┐
│ Git Push    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ GitHub      │
│ Actions     │
└──────┬──────┘
       │
       ├──► Run Tests
       │
       ├──► Train Models
       │
       ├──► Build Docker Image
       │
       ├──► Push to Registry
       │
       └──► Deploy to Cloud
              │
              ▼
       ┌─────────────┐
       │ Production  │
       │ Environment │
       └─────────────┘
```

---

## 🎯 Summary

**Current Architecture:**
- ✅ 3-tier system (Frontend, API, ML)
- ✅ RESTful API design
- ✅ Modular components
- ✅ Easy to scale

**Key Benefits:**
- 🚀 Fast predictions (<10ms)
- 📈 Scalable design
- 🔧 Easy to maintain
- 🎨 Clean separation of concerns
- 📚 Well documented

**Ready for:**
- ✅ Development
- ✅ Testing
- ✅ Demo
- ✅ Production (with enhancements)

---

**Built for Indian Farmers 🌾**
**Powered by AI 🤖**
