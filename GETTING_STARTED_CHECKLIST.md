# ✅ Getting Started Checklist - Khetastra AI

## 🎯 Complete This Checklist to Get Your System Running

---

## Phase 1: Setup (15 minutes)

### Prerequisites
- [ ] Python 3.8+ installed
  - Check: `python --version`
  - If not: Download from https://www.python.org/downloads/
  
- [ ] Node.js & npm installed
  - Check: `node --version` and `npm --version`
  - If not: Download from https://nodejs.org/

- [ ] Git installed (optional)
  - Check: `git --version`

### Install Dependencies

- [ ] Navigate to ml-backend folder
  ```bash
  cd ml-backend
  ```

- [ ] Install Python packages
  ```bash
  pip install -r requirements.txt
  ```
  Expected time: 2-3 minutes

- [ ] Verify installation
  ```bash
  python -c "import sklearn, fastapi, pandas; print('✅ All packages installed')"
  ```

---

## Phase 2: Generate Training Data (2 minutes)

- [ ] Run data generation script
  ```bash
  python data/generate_sample_data.py
  ```

- [ ] Verify files created
  - [ ] `data/crop_data.csv` exists
  - [ ] `data/weather_data.csv` exists

- [ ] Check data
  ```bash
  python -c "import pandas as pd; print(pd.read_csv('data/crop_data.csv').head())"
  ```

**Expected Output:**
```
   temperature  rainfall    ph  humidity    crop
0        28.5     220.3  6.2      75.8    Rice
1        22.1      85.4  6.8      62.3   Wheat
...
```

---

## Phase 3: Train ML Models (5 minutes)

### Train Crop Recommendation Model

- [ ] Run training script
  ```bash
  python train_crop_model.py
  ```

- [ ] Wait for training to complete (10-15 seconds)

- [ ] Check for success message
  ```
  ✨ TRAINING COMPLETE!
  🎯 Accuracy: 87.50%
  ```

- [ ] Verify model files created
  - [ ] `models/crop_model.pkl` exists
  - [ ] `models/crop_scaler.pkl` exists
  - [ ] `models/crop_model_metadata.json` exists

### Train Weather Prediction Model

- [ ] Run training script
  ```bash
  python train_weather_model.py
  ```

- [ ] Wait for training to complete (15-20 seconds)

- [ ] Check for success message
  ```
  ✨ TRAINING COMPLETE!
  Temperature MAE: 2.15°C
  Rainfall MAE: 12.34mm
  ```

- [ ] Verify model files created
  - [ ] `models/weather_temp_model.pkl` exists
  - [ ] `models/weather_rain_model.pkl` exists
  - [ ] `models/weather_scaler.pkl` exists
  - [ ] `models/weather_model_metadata.json` exists

---

## Phase 4: Start API Server (1 minute)

- [ ] Start the FastAPI server
  ```bash
  python main.py
  ```

- [ ] Look for startup message
  ```
  🚀 Starting Khetastra AI ML API Server
  📡 Server available at: http://localhost:8000
  ```

- [ ] Keep this terminal open (server is running)

- [ ] Open new terminal for next steps

---

## Phase 5: Test API (5 minutes)

### Test in Browser

- [ ] Open browser and go to: http://localhost:8000

- [ ] You should see welcome message:
  ```json
  {
    "message": "Khetastra AI - ML API",
    "version": "1.0.0"
  }
  ```

- [ ] Open API documentation: http://localhost:8000/docs

- [ ] You should see interactive API interface

### Test Crop Prediction

- [ ] In API docs, find `/predict/crop` endpoint

- [ ] Click "Try it out"

- [ ] Enter test data:
  ```json
  {
    "temperature": 28.0,
    "rainfall": 200.0,
    "ph": 6.5,
    "humidity": 80.0
  }
  ```

- [ ] Click "Execute"

- [ ] Check response (should show crop recommendations):
  ```json
  {
    "recommendations": [
      {"crop": "Rice", "confidence": 85.3},
      {"crop": "Sugarcane", "confidence": 78.1},
      {"crop": "Maize", "confidence": 65.2}
    ]
  }
  ```

### Test Weather Prediction

- [ ] Find `/predict/weather` endpoint

- [ ] Click "Try it out"

- [ ] Enter test data:
  ```json
  {
    "day_of_year": 180,
    "prev_temp": 30.0,
    "prev_rainfall": 50.0,
    "prev_humidity": 70.0
  }
  ```

- [ ] Click "Execute"

- [ ] Check response (should show predictions)

### Test Health Check

- [ ] Go to: http://localhost:8000/health

- [ ] Should see:
  ```json
  {
    "status": "healthy",
    "models": {
      "crop_model": true,
      "weather_model": true
    }
  }
  ```

---

## Phase 6: Start React Frontend (2 minutes)

- [ ] Open new terminal

- [ ] Navigate to project root
  ```bash
  cd ..
  ```

- [ ] Install npm dependencies (if not done)
  ```bash
  npm install
  ```

- [ ] Start development server
  ```bash
  npm run dev
  ```

- [ ] Look for message:
  ```
  Local: http://localhost:8080
  ```

- [ ] Open browser: http://localhost:8080

- [ ] You should see your Khetastra AI app

---

## Phase 7: Test End-to-End (5 minutes)

### Test Crop Recommendation Page

- [ ] Navigate to Crop Recommendation page

- [ ] Fill in the form:
  - Location: Rajkot
  - Soil Type: Loamy
  - pH: 6.5
  - Temperature: 28°C
  - Rainfall: 200mm
  - Humidity: 80%

- [ ] Click "Get Recommendations"

- [ ] Should see crop recommendations with confidence scores

### Test Integration

- [ ] Open browser console (F12)

- [ ] Check for any errors

- [ ] Network tab should show successful API calls

- [ ] Response should contain predictions

---

## Phase 8: Verify Everything (2 minutes)

### Check All Files Exist

```bash
# In ml-backend folder
ls data/crop_data.csv
ls data/weather_data.csv
ls models/crop_model.pkl
ls models/weather_temp_model.pkl
ls models/weather_rain_model.pkl
```

### Check Both Servers Running

- [ ] ML API: http://localhost:8000 ✅
- [ ] React App: http://localhost:8080 ✅

### Check API Endpoints

- [ ] http://localhost:8000/health ✅
- [ ] http://localhost:8000/docs ✅
- [ ] http://localhost:8000/models/info ✅

---

## 🎉 Success Criteria

You're ready when:

- ✅ Both servers are running
- ✅ API returns predictions
- ✅ React app displays results
- ✅ No errors in console
- ✅ Models loaded successfully

---

## 🐛 Troubleshooting

### Issue: "Module not found"
**Solution:**
```bash
pip install -r requirements.txt
```

### Issue: "File not found: crop_data.csv"
**Solution:**
```bash
python data/generate_sample_data.py
```

### Issue: "Model not loaded"
**Solution:**
```bash
python train_crop_model.py
python train_weather_model.py
```

### Issue: "Port already in use"
**Solution:**
- Kill existing process
- Or change port in main.py

### Issue: "CORS error"
**Solution:**
- Make sure both servers are running
- Check CORS settings in main.py

### Issue: "Connection refused"
**Solution:**
- Restart API server
- Check firewall settings

---

## 📚 Next Steps After Setup

### Immediate
- [ ] Read `ML_TRAINING_GUIDE.md`
- [ ] Understand training code
- [ ] Explore API documentation
- [ ] Test different inputs

### Short-term
- [ ] Modify sample data
- [ ] Add more crops
- [ ] Improve UI
- [ ] Add error handling

### Long-term
- [ ] Get real data
- [ ] Add disease detection
- [ ] Deploy to cloud
- [ ] Mobile app

---

## 📞 Need Help?

**Documentation:**
- `START_HERE.md` - Quick start
- `ML_TRAINING_GUIDE.md` - Complete guide
- `WHAT_I_BUILT.md` - Detailed explanations
- `ARCHITECTURE.md` - System design

**API Docs:**
- http://localhost:8000/docs

**Common Commands:**
```bash
# Start ML API
cd ml-backend && python main.py

# Start React
npm run dev

# Retrain models
python train_crop_model.py
python train_weather_model.py

# Generate new data
python data/generate_sample_data.py
```

---

## ✅ Final Checklist

Before moving forward, ensure:

- [ ] Python dependencies installed
- [ ] Training data generated
- [ ] Crop model trained (85%+ accuracy)
- [ ] Weather model trained
- [ ] API server running
- [ ] React app running
- [ ] API endpoints tested
- [ ] End-to-end flow working
- [ ] No errors in console
- [ ] Documentation read

---

## 🎯 You're Ready When...

```
✅ ML API Server: Running on port 8000
✅ React Frontend: Running on port 8080
✅ Crop Model: Loaded and predicting
✅ Weather Model: Loaded and predicting
✅ API Health: Healthy
✅ Test Predictions: Working
✅ UI Integration: Connected
```

---

**Congratulations! Your ML-powered farming assistant is ready! 🎉🌾**

**Time to start helping farmers! 🚜🌱**
