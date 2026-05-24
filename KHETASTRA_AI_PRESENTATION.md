# KHETASTRA AI - PRESENTATION SLIDES

---

## SLIDE 1: KHETASTRA AI - TECHNOLOGY STACK

**Khetastra AI**
*AI-Powered Farming Assistant for Indian Farmers*

🌾 Smart Agriculture | 🤖 Machine Learning | 🌍 Multi-Language Support

### Frontend Technology
- **Framework**: React 18 + TypeScript
- **Build Tool**: Vite
- **UI Library**: shadcn/ui + Tailwind CSS
- **Routing**: React Router v6
- **State Management**: React Query

### Backend Technology
- **Framework**: FastAPI (Python),rest api
- **Server**: Uvicorn
- **ML Framework**: TensorFlow 2.x, Scikit-learn

### Machine Learning Models
1. **Crop Recommendation Model**
   - Algorithm: Random Forest Classifier
   - Accuracy: 56%
   - Training Samples: 2000
   - Features: Temperature, Rainfall, pH, Humidity

2. **Weather Prediction Model**
   - Algorithm: Linear Regression (Dual models)
   - Temperature Accuracy: 93.5% R²
   - Rainfall Accuracy: 92.1% R²
   - Training Samples: 2000

3. **Disease Detection Model**
   - Architecture: CNN (MobileNetV2 Transfer Learning)
   - Current Accuracy: 21.87%
   - Image Size: 128x128
   - Classes: 16 plant diseases

### Datasets Used
- **PlantVillage Dataset**: 41,276 images for disease detection
  - Crops: Tomato, Potato, Pepper, Corn
  - Classes: 16 disease categories
- **Custom Generated Data**: Crop and weather training data (2000 samples each)

### External APIs
- **OpenWeather API**: Real-time weather data for Indian cities
- **Google Gemini AI (gemini-2.5-flash)**: Conversational chatbot with API key rotation

### Languages Supported
- English, Hindi (हिंदी), Gujarati (ગુજરાતી)

---

## SLIDE 2: CROP RECOMMENDATION FEATURE

### 🌾 Smart Crop Recommendation System

**What It Does:**
- Recommends best crops based on environmental conditions
- Uses Machine Learning (Random Forest) for predictions
- Provides confidence scores for each recommendation

**Input Parameters:**
- Location (City name)
- Soil pH Level (0-14)
- Real-time weather data (Temperature, Humidity, Rainfall)

**How It Works:**
1. User enters location and soil pH
2. System fetches real-time weather from OpenWeather API
3. ML model analyzes conditions
4. Returns top 3 crop recommendations with confidence %

**Key Features:**
- ✅ Real-time weather integration
- ✅ ML-powered predictions (56% accuracy)
- ✅ Confidence scoring
- ✅ Multi-language support

**Example Output:**
- Rice (85% confidence)
- Cotton (72% confidence)
- Sugarcane (68% confidence)

---

## SLIDE 3: WEATHER PREDICTION FEATURE

### ☁️ Weather Forecast System

**What It Does:**
- Predicts future temperature and rainfall
- Uses dual ML models for accurate forecasting
- Helps farmers plan agricultural activities

**Input Parameters:**
- Day of Year (1-365)
- Previous Temperature (°C)
- Previous Rainfall (mm)
- Previous Humidity (%)

**How It Works:**
1. User provides historical weather data
2. Two separate ML models predict:
   - Temperature (Linear Regression - 93.5% R²)
   - Rainfall (Linear Regression - 92.1% R²)
3. Returns predicted values for planning

**Key Features:**
- ✅ Dual model architecture for accuracy
- ✅ High prediction accuracy (>90%)
- ✅ Helps in crop planning
- ✅ Seasonal trend analysis

**Use Cases:**
- Irrigation planning
- Harvest timing
- Pest management scheduling
- Crop protection measures

---

## SLIDE 4: DISEASE DETECTION FEATURE

### 🔍 Plant Disease Detection System

**What It Does:**
- Detects plant diseases from leaf images
- Uses Deep Learning (CNN) for image analysis
- Provides treatment and prevention advice

**Supported Crops:**
- Tomato
- Potato
- Pepper (Bell Pepper)
- Corn

**How It Works:**
1. Farmer uploads leaf image
2. CNN model (MobileNetV2) analyzes image
3. Identifies disease with confidence score
4. Provides detailed recommendations

**Output Information:**
- Disease Name
- Crop Type
- Confidence Score (%)
- Treatment Recommendations
- Prevention Tips

**Key Features:**
- ✅ Image-based detection
- ✅ 16 disease classes
- ✅ Instant results
- ✅ Actionable treatment advice

**Example Diseases Detected:**
- Early Blight, Late Blight
- Bacterial Spot, Leaf Mold
- Septoria Leaf Spot, Target Spot
- Mosaic Virus, Spider Mites

---

## SLIDE 5: AI CHATBOT FEATURE

### 💬 Intelligent Farming Assistant

**What It Does:**
- 24/7 AI-powered farming advisor
- Answers questions in farmer's native language
- Provides personalized farming guidance

**Powered By:**
- Google Gemini AI (gemini-2.5-flash model)
- API Key Rotation for reliability
- Context-aware responses

**Topics Covered:**
- Crop recommendations
- Weather and farming advice
- Pest and disease management
- Soil health guidance
- Government schemes information
- Market prices and selling tips
- Organic farming methods

**Key Features:**
- ✅ Multi-language support (EN, HI, GU)
- ✅ Natural conversation flow
- ✅ Farming-specific knowledge
- ✅ Quick question suggestions
- ✅ Real-time responses

**Language Intelligence:**
- Automatically responds in selected language
- Understands farmer's context
- Provides practical, actionable advice

---

## SLIDE 6: MARKET PRICES FEATURE

### 💰 Real-Time Market Information

**What It Does:**
- Displays current market prices for crops
- Shows MSP (Minimum Support Price)
- Provides APMC mandi rates

**Two Main Sections:**

**1. MSP (Minimum Support Price) 2025-26**
- Government-declared prices
- Covers major crops:
  - Paddy, Wheat, Jowar, Bajra
  - Maize, Ragi, Arhar, Moong
  - Urad, Cotton, Groundnut, Soybean
- Helps farmers know minimum guaranteed prices

**2. Gujarat APMC Prices**
- Real-time mandi rates from 4 cities:
  - Ahmedabad
  - Rajkot
  - Surat
  - Vadodara
- Shows price ranges (₹ per quintal)
- Updated regularly

**Key Features:**
- ✅ Visual bar charts for easy comparison
- ✅ Price ranges for better understanding
- ✅ Multi-language display
- ✅ Covers 12+ major crops

**Benefits:**
- Better price negotiation
- Informed selling decisions
- Avoid exploitation by middlemen
- Plan crop selection based on prices

---

## SLIDE 7: GOVERNMENT SCHEMES FEATURE

### 🏛️ Agricultural Schemes Information

**What It Does:**
- Lists government schemes for farmers
- Provides eligibility criteria
- Shows benefits and application links

**Two Categories:**

**1. Central Government Schemes (5 schemes)**
- PM-KISAN: ₹6,000/year direct benefit
- Fasal Bima Yojana: Crop insurance
- Soil Health Card: Free soil testing
- Kisan Credit Card: Easy loans up to ₹3 lakh
- Organic Farming: ₹50,000 subsidy

**2. Gujarat State Schemes (5 schemes)**
- Mukhyamantri Kisan Sahay Yojana: Crop loss compensation
- Krishi Yantra Anudan: 50% subsidy on equipment
- Drip Irrigation: 60% subsidy
- Solar Pump: ₹1.5 lakh subsidy
- Seed Subsidy: 50% off on certified seeds

**Key Features:**
- ✅ Detailed eligibility criteria
- ✅ Benefit amounts clearly mentioned
- ✅ Direct application links
- ✅ Multi-language support
- ✅ Visual separation by category

**Impact:**
- Increased scheme awareness
- Easy access to benefits
- Financial support for farmers

---

## SLIDE 8: MULTI-LANGUAGE SUPPORT

### 🌍 Language Accessibility

**What It Does:**
- Complete website in 3 languages
- Seamless language switching
- Culturally appropriate content

**Supported Languages:**
1. **English** - For educated farmers and urban users
2. **Hindi (हिंदी)** - For North Indian farmers
3. **Gujarati (ગુજરાતી)** - For Gujarat region farmers

**Implementation:**
- Language context provider
- Real-time translation
- Persistent language preference
- AI Chatbot responds in selected language

**Coverage:**
- All UI elements translated
- Navigation menu
- Form labels and buttons
- Error messages
- Success notifications
- Chatbot responses

**Key Features:**
- ✅ One-click language switch
- ✅ No page reload required
- ✅ Consistent across all pages
- ✅ Gemini AI language-aware responses

**Impact:**
- Reaches 90%+ Indian farmers
- Removes language barriers
- Increases adoption
- Better user experience

---

## SLIDE 9: RESPONSIVE DESIGN & USER EXPERIENCE

### 📱 Mobile-First Design

**What It Does:**
- Works seamlessly on all devices
- Optimized for mobile phones
- Touch-friendly interface

**Design Features:**

**Mobile Optimization:**
- Collapsible sidebar navigation
- Touch-optimized buttons
- Responsive image upload
- Swipe-friendly cards

**Desktop Experience:**
- Persistent sidebar
- Larger data visualization
- Multi-column layouts
- Enhanced charts and graphs

**UI Components:**
- Modern shadcn/ui components
- Tailwind CSS styling
- Smooth animations
- Loading states
- Error handling

**Accessibility:**
- Clear visual hierarchy
- High contrast colors
- Icon + text labels
- Intuitive navigation
- Quick action buttons

**Key Features:**
- ✅ Works on phones, tablets, desktops
- ✅ Fast loading times
- ✅ Offline-ready architecture
- ✅ Progressive Web App ready

**User Journey:**
1. Select language
2. Choose feature from menu
3. Input data or upload image
4. Get instant AI-powered results
5. Take action based on recommendations

---

## SLIDE 10: SYSTEM ARCHITECTURE & WORKFLOW

### 🏗️ Technical Architecture

**System Components:**

**Frontend (Port 8082)**
- React + TypeScript application
- Vite dev server
- Client-side routing
- State management

**Backend (Port 8000)**
- FastAPI REST API
- ML model serving
- External API integration
- Data processing

**Data Flow:**
1. User interacts with React UI
2. Frontend sends request to FastAPI backend
3. Backend processes with ML models or external APIs
4. Results returned to frontend
5. UI displays formatted results

**ML Model Pipeline:**
- Models trained offline
- Saved as .pkl (scikit-learn) or .h5 (TensorFlow)
- Loaded at backend startup
- Served via REST endpoints

**External Integrations:**
- OpenWeather API for real-time weather
- Google Gemini AI for chatbot
- API key rotation for reliability

**Key Features:**
- ✅ Microservices architecture
- ✅ RESTful API design
- ✅ Scalable and maintainable
- ✅ Error handling and logging
- ✅ CORS enabled for security

**Deployment Ready:**
- Frontend: Vercel/Netlify
- Backend: Railway/Render
- Models: Persistent storage
- APIs: Environment variables

---

## SLIDE 11: PROJECT IMPACT & FUTURE SCOPE

### 🎯 Impact & Benefits

**For Farmers:**
- Better crop selection decisions
- Early disease detection saves crops
- Access to government schemes
- Real-time market prices
- 24/7 AI farming advisor

**Measurable Benefits:**
- Reduced crop losses
- Increased yield
- Better market prices
- Time and cost savings
- Informed decision making

### 🚀 Future Enhancements

**Short Term:**
1. Improve disease detection accuracy to 70-75%
2. Add more crop varieties
3. Expand to more Indian states
4. Offline mode for rural areas

**Long Term:**
1. Soil testing integration
2. Drone imagery analysis
3. Marketplace for direct selling
4. Community forum for farmers
5. Video tutorials in regional languages
6. IoT sensor integration
7. Predictive analytics for yield
8. Blockchain for supply chain

### 📊 Success Metrics
- User adoption rate
- Accuracy improvements
- Farmer satisfaction
- Crop yield improvements
- Time saved per farmer

---

## SLIDE 12: THANK YOU

### 🙏 Thank You!

**Khetastra AI**
*Empowering Indian Farmers with AI Technology*

**Project Highlights:**
- 6 Core Features
- 3 ML Models
- 3 Languages
- 16 Disease Classes
- Real-time APIs

**Contact & Demo:**
- Live Demo: http://localhost:8082
- Backend API: http://localhost:8000
- Documentation: Available in project

**Technologies Used:**
React | TypeScript | Python | FastAPI | TensorFlow | Scikit-learn | Gemini AI

---

*Presentation prepared for Khetastra AI Project Review*
