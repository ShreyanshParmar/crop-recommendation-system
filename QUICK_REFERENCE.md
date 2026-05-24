# 🚀 KHETASTRA AI - QUICK REFERENCE

## ⚡ Start System (2 Commands)

```bash
# Terminal 1 - Backend
cd ml-backend
python main.py

# Terminal 2 - Frontend  
npm run dev
```

---

## 🌐 Access URLs

| Service | URL | Purpose |
|---------|-----|---------|
| **Frontend** | http://localhost:8082 | Main web app |
| **Backend API** | http://localhost:8000 | REST API |
| **API Docs** | http://localhost:8000/docs | Interactive docs |

---

## 🎯 API Quick Test

### Test Crop Prediction
```bash
curl -X POST http://localhost:8000/predict/crop \
  -H "Content-Type: application/json" \
  -d '{"temperature":28,"rainfall":220,"ph":6.5,"humidity":70}'
```

### Test Weather Prediction
```bash
curl -X POST http://localhost:8000/predict/weather \
  -H "Content-Type: application/json" \
  -d '{"day_of_year":150,"prev_temp":30,"prev_rainfall":5,"prev_humidity":65}'
```

### Test Real Weather
```bash
curl http://localhost:8000/weather/Vadodara
```

### Test Chatbot
```bash
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"What is the best crop for summer?","language":"en"}'
```

### Check Health
```bash
curl http://localhost:8000/health
```

---

## 🔑 API Keys

| Service | Key | Status |
|---------|-----|--------|
| **OpenWeather** | `eb6d99a09bd4870d3ebee3527220005d` | ✅ Active |
| **Gemini AI** | `AIzaSyARIA83NWnkraXMf3089ugVVBQzRmCxhtc` | ✅ Active |

---

## 📊 ML Models

| Model | Type | Accuracy | File |
|-------|------|----------|------|
| **Crop** | Random Forest Classifier | 56% | `crop_model.pkl` |
| **Weather Temp** | Random Forest Regressor | 93.5% R² | `weather_temp_model.pkl` |
| **Weather Rain** | Random Forest Regressor | 92.1% R² | `weather_rain_model.pkl` |

---

## 🗣️ Languages Supported

- **English (EN)** - Default
- **Hindi (HI)** - हिंदी
- **Gujarati (GU)** - ગુજરાતી

---

## 📱 Features

✅ Crop Recommendation (ML)
✅ Weather Prediction (ML)
✅ Real Weather Data (OpenWeather)
✅ AI Chatbot (Gemini)
✅ Multilingual UI
✅ Disease Detection (UI ready)
✅ Market Prices (UI ready)
✅ Government Schemes (UI ready)

---

## 🛠️ Tech Stack

**Backend:** Python + FastAPI + scikit-learn + Google Gemini
**Frontend:** React + TypeScript + Vite + Tailwind CSS
**ML:** Random Forest (Classification + Regression)
**AI:** Google Gemini 2.5 Flash

---

## 📖 Documentation

| File | Purpose |
|------|---------|
| `START_HERE.md` | Quick start guide |
| `PROJECT_SUMMARY.md` | Complete overview |
| `ML_TRAINING_GUIDE.md` | ML training steps |
| `GEMINI_CHATBOT_WORKING.md` | Chatbot details |
| `SYSTEM_STATUS_FINAL.md` | System status |
| `QUICK_REFERENCE.md` | This file |

---

## 🔧 Troubleshooting

**Backend won't start?**
```bash
cd ml-backend
pip install -r requirements.txt
python main.py
```

**Frontend won't start?**
```bash
npm install
npm run dev
```

**CORS errors?**
- Backend is configured for port 8082
- Check frontend is running on correct port

**Chatbot not working?**
- Check Gemini API key is valid
- Check backend logs for errors
- Test endpoint: `curl http://localhost:8000/health`

---

## 🎯 Common Tasks

### Retrain Models
```bash
cd ml-backend
python train_crop_model.py
python train_weather_model.py
```

### Generate New Data
```bash
cd ml-backend/data
python generate_sample_data.py
```

### View API Docs
Open: http://localhost:8000/docs

### Check System Health
```bash
curl http://localhost:8000/health
```

---

## 📊 System Status

**Backend:** 🟢 Running (Port 8000)
**Frontend:** 🟢 Running (Port 8082)
**ML Models:** 🟢 Loaded
**Gemini AI:** 🟢 Connected
**Weather API:** 🟢 Connected

---

## 🎉 Ready to Use!

Your Smart Farming Assistant is fully operational and ready to help farmers! 🌾

**Access the app:** http://localhost:8082

---

**Last Updated:** February 20, 2026
