# 🧪 Local Testing Guide

Follow these steps to test your application locally before deploying.

## ✅ Step-by-Step Testing

### 1. Start the Backend

```bash
# Navigate to backend folder
cd backend

# Create and activate virtual environment
python -m venv venv

# Activate it:
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Start the server
python main.py
```

**Expected output:**
```
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

**✓ Test**: Open browser and go to `http://localhost:8000`  
You should see: `{"message": "E-Commerce Inventory Intelligence API", "status": "running"}`

---

### 2. Start the Frontend

Open a **new terminal** (keep backend running):

```bash
# Navigate to frontend folder
cd frontend

# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Start development server
npm start
```

**Expected output:**
```
Compiled successfully!
You can now view inventory-dashboard in the browser.
  Local:            http://localhost:3000
```

**✓ Test**: Browser should automatically open to `http://localhost:3000`  
You should see the dashboard with "No data yet" message.

---

### 3. Upload Sample Data

1. Click **"Upload Sales Report"** button
2. Select `sample-data/amazon_sample.csv`
3. Wait for success message
4. Dashboard should populate with data!

**Expected Results:**
- Summary cards show numbers
- Manufacturing Queue appears (if stock is low)
- Platform Performance shows Amazon
- Top/Bottom Performers sections populate

---

### 4. Upload Multiple Platform Data

Test the multi-platform feature:

1. Upload `sample-data/flipkart_sample.csv`
2. Upload `sample-data/shopify_sample.csv`
3. Refresh the page

**Expected Results:**
- Platform Performance chart shows 3 platforms
- All data is combined at variant level
- Manufacturing queue updates

---

### 5. Test API Endpoints Directly

Use browser or tools like Postman/curl:

#### Get Dashboard Data
```bash
curl http://localhost:8000/dashboard?days=30
```

Should return JSON with summary, variants, platform_performance, etc.

#### Update Inventory
```bash
curl -X POST "http://localhost:8000/inventory/update?sku=DOG-CARRIER-RED-01&current_stock=10&variant_name=Test"
```

Should return: `{"message": "Inventory updated successfully", ...}`

#### View All Inventory
```bash
curl http://localhost:8000/inventory
```

Should return array of all inventory items.

---

## 🔍 What to Look For

### ✅ Green Flags (Everything working):
- No errors in terminal/console
- File uploads succeed quickly (<5 seconds)
- Dashboard shows correct numbers
- Charts render properly
- Responsive design (try resizing browser)

### ⚠️ Yellow Flags (Fixable issues):
- CORS warnings in browser console → Check backend CORS settings
- Slow uploads → Check file size (should be <10MB)
- Missing data → Check CSV column names match expected format

### ❌ Red Flags (Need attention):
- "Failed to fetch" errors → Backend not running or wrong URL
- Blank dashboard after upload → Check browser console for errors
- File upload fails → Check CSV format matches platform expected format
- Database errors → Delete `inventory.db` and restart backend

---

## 🧹 Reset/Clean Database

If you want to start fresh:

```bash
# Stop backend (Ctrl+C)
# Delete database
rm backend/inventory.db

# Restart backend
python backend/main.py
```

Database will be recreated automatically.

---

## 📊 Sample Data Overview

The sample files contain:
- **Time period**: Jan 15 - Feb 8, 2024 (25 days)
- **Variants**: 5 different dog carrier designs
- **Platforms**: Amazon, Flipkart, Shopify
- **Total orders**: ~150 across all platforms
- **Returns**: ~10% return rate

This gives you a realistic dataset to test all features.

---

## 🎯 Key Features to Test

| Feature | How to Test | Expected Result |
|---------|-------------|-----------------|
| File Upload | Upload any sample CSV | Success message, data appears |
| Manufacturing Queue | Check products with low stock | Shows urgency, recommended qty |
| Platform Performance | Upload multi-platform data | Pie chart with all platforms |
| Top Performers | View after upload | Top 5 by last 7 days sales |
| Return Rate | Check platform table | Shows % returns per platform |
| Responsive Design | Resize browser window | Layout adjusts smoothly |
| Daily Run Rate | Check variant table | Shows avg sales per day |
| Days of Coverage | Check manufacturing queue | Shows how many days stock lasts |

---

## 🐛 Common Issues & Solutions

### "Module not found" errors
```bash
# Backend:
pip install -r requirements.txt

# Frontend:
cd frontend
npm install
```

### Port already in use
```bash
# Backend (change port in main.py):
uvicorn.run(app, host="0.0.0.0", port=8001)  # Change to 8001

# Frontend (create .env):
PORT=3001  # Add this to frontend/.env
```

### CORS errors
Check `backend/main.py` has:
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # Change to specific domain in production
    ...
)
```

---

## ✨ Customization Ideas to Test

1. **Change colors**: Edit `frontend/src/App.css`
2. **Add more metrics**: Modify `backend/main.py` dashboard endpoint
3. **Custom CSV format**: Add parser in `SalesReportParser` class
4. **Email alerts**: Add logic in manufacturing queue

---

## 🎉 Ready for Deployment?

If all tests pass:
1. ✓ Backend runs without errors
2. ✓ Frontend connects to backend
3. ✓ File uploads work
4. ✓ Dashboard displays correctly
5. ✓ All sample files process successfully

**You're ready!** Move to `DEPLOYMENT.md` for next steps.

---

## 📞 Need Help?

- Check main `README.md` for troubleshooting
- Review API endpoint responses for errors
- Check browser console (F12) for frontend errors
- Check terminal for backend errors
