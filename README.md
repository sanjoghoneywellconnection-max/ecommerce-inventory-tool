# E-Commerce Inventory Intelligence Dashboard

A powerful analytics dashboard for Indian e-commerce sellers to optimize manufacturing and inventory management across Amazon, Flipkart, and Shopify.

## 🎯 Key Features

- **📊 Multi-Platform Analytics** - Combines sales data from Amazon, Flipkart & Shopify
- **🔧 Manufacturing Queue** - Shows which products need manufacturing by when
- **📈 Performance Tracking** - Top/bottom performers in last 7 days
- **📦 Inventory Intelligence** - Daily run rate, days of coverage for each variant
- **↩️ Return Analysis** - Track return rates by product and platform
- **🎨 Clean Dashboard** - Beautiful, easy-to-use interface

## 🚀 Quick Start (Local Development)

### Prerequisites
- Python 3.8 or higher
- Node.js 16 or higher
- Git

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd ecommerce-inventory-tool
```

### 2. Setup Backend (FastAPI)
```bash
cd backend
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On Mac/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run the backend server
python main.py
```
Backend will run on `http://localhost:8000`

### 3. Setup Frontend (React)
```bash
# Open a new terminal
cd frontend

# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Start the development server
npm start
```
Frontend will run on `http://localhost:3000`

## 📤 How to Use

1. **Upload Sales Reports**
   - Click "Upload Sales Report" button
   - Select your CSV/Excel file from Amazon, Flipkart, or Shopify
   - The system auto-detects the platform format

2. **View Dashboard**
   - Manufacturing Queue shows products that need restocking
   - Platform Performance shows sales distribution
   - Top/Bottom Performers help identify winners and losers

3. **Update Inventory** (Optional)
   - Use the API endpoint `/inventory/update` to set current stock levels
   - Example: `POST /inventory/update?sku=DOG-CARRIER-01&current_stock=50`

## 🌐 Deployment Guide

### Option 1: Deploy to Railway (Recommended - Easy & Free)

#### Backend Deployment:
1. Go to [railway.app](https://railway.app) and sign up
2. Click "New Project" → "Deploy from GitHub repo"
3. Select your repository
4. Set root directory to `/backend`
5. Add build command: `pip install -r requirements.txt`
6. Add start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
7. Railway will give you a URL like `https://your-app.railway.app`

#### Frontend Deployment:
1. Go to [vercel.com](https://vercel.com) and sign up
2. Click "New Project" → Import your repository
3. Set root directory to `/frontend`
4. Add environment variable:
   - `REACT_APP_API_URL` = Your Railway backend URL
5. Deploy! Vercel will give you a URL

### Option 2: Deploy to Render

#### Backend:
1. Go to [render.com](https://render.com)
2. New → Web Service
3. Connect your repository
4. Root directory: `/backend`
5. Build command: `pip install -r requirements.txt`
6. Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`

#### Frontend:
1. New → Static Site
2. Root directory: `/frontend`
3. Build command: `npm install && npm run build`
4. Publish directory: `build`
5. Add environment variable with your backend URL

### Option 3: VPS Deployment (DigitalOcean, AWS, etc.)

```bash
# SSH into your server
ssh user@your-server-ip

# Clone repository
git clone <your-repo-url>
cd ecommerce-inventory-tool

# Setup backend
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Install PM2 for process management
npm install -g pm2

# Start backend with PM2
pm2 start "uvicorn main:app --host 0.0.0.0 --port 8000" --name inventory-backend

# Setup frontend
cd ../frontend
npm install
npm run build

# Serve with nginx or use PM2
npm install -g serve
pm2 start "serve -s build -l 3000" --name inventory-frontend

# Setup nginx as reverse proxy (optional but recommended)
```

## 📋 Sample CSV Format

### Amazon Format:
```csv
order-date,sku,product-name,quantity,item-price
2024-02-01,DOG-CARRIER-01,Dog Carrier Red,2,1299
2024-02-01,DOG-CARRIER-02,Dog Carrier Blue,1,1399
```

### Flipkart Format:
```csv
order_date,sku,product_title,quantity,selling_price
2024-02-01,DOG-CARRIER-01,Dog Carrier Red,3,1299
```

### Shopify Format:
```csv
created_at,lineitem_sku,lineitem_name,lineitem_quantity,lineitem_price
2024-02-01,DOG-CARRIER-01,Dog Carrier Red,2,1299
```

## 🔧 API Endpoints

- `POST /upload` - Upload sales report (CSV/Excel)
- `GET /dashboard?days=30` - Get dashboard analytics
- `POST /inventory/update` - Update inventory stock
- `GET /inventory` - Get all inventory data

## 💰 Cost Estimate

**Free Tier (for testing):**
- Railway: Free tier available
- Vercel: Free for hobby projects
- **Total: ₹0/month**

**Production Setup:**
- Railway (Backend): $5/month
- Vercel (Frontend): Free
- Custom domain: ~₹500/year
- **Total: ~₹550/month**

## 🐛 Troubleshooting

### "Cannot connect to backend"
- Check if backend is running on correct port
- Update `REACT_APP_API_URL` in frontend `.env`
- Check CORS settings in backend

### "File upload fails"
- Ensure CSV format matches expected columns
- Check file size (max 10MB)
- Verify column names match platform format

### "Dashboard shows no data"
- Upload at least one sales report first
- Check browser console for errors
- Verify database file exists in backend folder

## 📞 Support

For issues or questions:
1. Check the troubleshooting section above
2. Review sample CSV formats
3. Contact: [your-email@example.com]

## 📄 License

MIT License - feel free to use and modify

## 🚀 Next Steps / Roadmap

- [ ] Add user authentication
- [ ] Email alerts for low stock
- [ ] WhatsApp integration for notifications
- [ ] Excel export functionality
- [ ] Historical trends and forecasting
- [ ] Mobile app (React Native)

---

Built with ❤️ for Indian E-commerce Sellers
