# Disease Detection Setup Guide

## Overview
Complete guide to train and deploy the plant disease detection model using PlantVillage dataset.

## Prerequisites
- PlantVillage dataset downloaded at: `C:\Users\Shreyansh.P\Downloads\archive\PlantVillage`
- Python 3.8+ installed
- TensorFlow dependencies installed

## Step 1: Install Dependencies

```bash
cd ml-backend
pip install -r requirements.txt
```

This will install:
- TensorFlow 2.13.0
- Keras 2.13.1
- Pillow (image processing)
- python-multipart (file uploads)

## Step 2: Train the Model

```bash
cd ml-backend
python train_disease_model.py
```

**Training Details:**
- Dataset: PlantVillage (54,000+ images, 38 classes)
- Model: CNN with MobileNetV2 (transfer learning)
- Image Size: 224x224 pixels
- Epochs: 10 (with early stopping)
- Expected Time: 30-60 minutes on CPU, 10-15 minutes on GPU
- Expected Accuracy: 90-95%

**What happens during training:**
1. Loads images from PlantVillage folder
2. Splits into training (80%) and validation (20%)
3. Applies data augmentation (rotation, flip, zoom)
4. Trains CNN model
5. Saves model to `models/disease_model.h5`
6. Saves class labels to `models/disease_labels.json`
7. Saves metadata to `models/disease_model_metadata.json`

## Step 3: Verify Model Files

After training, check that these files exist:
```
ml-backend/
  models/
    disease_model.h5          ← Trained model (50-100 MB)
    disease_labels.json       ← Class labels mapping
    disease_model_metadata.json ← Training info
```

## Step 4: Start ML Backend

```bash
cd ml-backend
python main.py
```

The backend will:
- Load disease detection model
- Start FastAPI server on port 8000
- Enable `/predict/disease` endpoint

## Step 5: Test Disease Detection

### Option A: Using Frontend
1. Start React frontend: `npm run dev` (port 8082)
2. Go to Disease Detection page
3. Upload a plant leaf image
4. Click "Detect Disease (ML)"
5. View results with treatment recommendations

### Option B: Using API Directly
```bash
curl -X POST http://localhost:8000/predict/disease \
  -F "file=@path/to/leaf_image.jpg"
```

## Supported Crops & Diseases

**Crops:** Tomato, Potato, Pepper Bell, Corn, Grape, Apple, Cherry, Peach, Strawberry, etc.

**Diseases:**
- Bacterial Spot
- Early Blight
- Late Blight
- Leaf Mold
- Septoria Leaf Spot
- Spider Mites
- Target Spot
- Tomato Mosaic Virus
- Yellow Leaf Curl Virus
- Healthy (no disease)

## Model Architecture

```
MobileNetV2 (pre-trained on ImageNet)
  ↓
GlobalAveragePooling2D
  ↓
Dropout (0.3)
  ↓
Dense (256, ReLU)
  ↓
Dropout (0.3)
  ↓
Dense (38, Softmax) ← Output layer
```

## API Response Format

```json
{
  "disease": "Early Blight",
  "confidence": 94.5,
  "crop": "Tomato",
  "treatment": "Use fungicides containing chlorothalonil...",
  "prevention": "Rotate crops yearly. Mulch soil..."
}
```

## Troubleshooting

### Issue: "Dataset not found"
- Verify path: `C:\Users\Shreyansh.P\Downloads\archive\PlantVillage`
- Check folder structure has disease folders inside

### Issue: "Out of memory during training"
- Reduce BATCH_SIZE in `train_disease_model.py` (try 16 or 8)
- Close other applications
- Use smaller image size (try 128 instead of 224)

### Issue: "Model not loaded in backend"
- Ensure training completed successfully
- Check `models/disease_model.h5` exists
- Restart backend server

### Issue: "Low accuracy (<80%)"
- Train for more epochs (increase EPOCHS to 15-20)
- Check dataset quality
- Ensure all disease folders have images

## Performance Optimization

### For Faster Training:
- Use GPU if available (CUDA-enabled)
- Reduce image size to 128x128
- Use fewer epochs with early stopping

### For Better Accuracy:
- Train for more epochs (15-20)
- Fine-tune the base model (set `base_model.trainable = True`)
- Add more data augmentation
- Use ensemble of multiple models

## Next Steps

1. ✅ Train model (30-60 min)
2. ✅ Verify model files created
3. ✅ Start ML backend
4. ✅ Test with sample images
5. ✅ Deploy to production

## Production Deployment

For production use:
- Use GPU server for faster inference
- Implement image size validation
- Add rate limiting
- Cache predictions
- Monitor model performance
- Retrain periodically with new data

## Dataset Credits

PlantVillage Dataset:
- 54,000+ images
- 38 disease classes
- 14 crop species
- Source: https://www.kaggle.com/datasets/emmarex/plantdisease
- License: Public Domain

## Support

If you encounter issues:
1. Check this guide
2. Review training logs
3. Test with sample images from dataset
4. Verify all dependencies installed
