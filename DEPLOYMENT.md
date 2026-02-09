# 🚀 Deployment Guide

This guide will help you deploy your E-Commerce Inventory Intelligence Dashboard to the cloud for **FREE** (or very low cost).

## 📋 Prerequisites

1. GitHub account
2. Railway account (sign up at railway.app)
3. Vercel account (sign up at vercel.com)

## 🎯 Deployment Steps

### Part 1: Push Your Code to GitHub

```bash
# Initialize git repository (if not already done)
cd ecommerce-inventory-tool
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit - Inventory Intelligence Dashboard"

# Create a new repository on GitHub (via their website)
# Then link it to your local repository:
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git

# Push to GitHub
git push -u origin main
```

---

### Part 2: Deploy Backend to Railway

#### Step 1: Create Railway Project
1. Go to [railway.app](https://railway.app)
2. Sign in with GitHub
3. Click **"New Project"**
4. Select **"Deploy from GitHub repo"**
5. Select your `ecommerce-inventory-tool` repository

#### Step 2: Configure Backend Service
1. After importing, Railway will ask which service to deploy
2. Click **"Add variables"** or go to **Settings**
3. Set the following:
   - **Root Directory**: `/backend`
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `uvicorn main:app --host 0.0.0.0 --port $PORT`

#### Step 3: Get Your Backend URL
1. Go to **Settings** → **Networking**
2. Click **"Generate Domain"**
3. Copy the URL (e.g., `https://your-app.railway.app`)
4. **Save this URL** - you'll need it for the frontend!

#### Step 4: Add SQLite Persistent Storage (Optional but Recommended)
1. Go to **Settings** → **Volumes**
2. Click **"Add Volume"**
3. Mount path: `/app` (this persists your database)

**Your backend is now live! 🎉**

Test it by visiting: `https://your-app.railway.app` in your browser

---

### Part 3: Deploy Frontend to Vercel

#### Step 1: Create Vercel Project
1. Go to [vercel.com](https://vercel.com)
2. Sign in with GitHub
3. Click **"Add New Project"**
4. Select your `ecommerce-inventory-tool` repository

#### Step 2: Configure Frontend Build
1. **Root Directory**: `frontend`
2. **Build Command**: Leave as default (`npm run build`)
3. **Output Directory**: `build`

#### Step 3: Add Environment Variable
⚠️ **CRITICAL STEP** - Don't skip this!

1. Before deploying, go to **"Environment Variables"**
2. Add the following variable:
   - **Key**: `REACT_APP_API_URL`
   - **Value**: Your Railway backend URL (from Part 2, Step 3)
   - Example: `https://your-app.railway.app`

3. Click **"Deploy"**

**Your frontend is now live! 🚀**

Vercel will give you a URL like: `https://your-app.vercel.app`

---

### Part 4: Test Your Deployment

1. Visit your Vercel URL: `https://your-app.vercel.app`
2. Click **"Upload Sales Report"**
3. Upload one of the sample CSV files from `sample-data/` folder
4. The dashboard should populate with data!

---

## 🔧 Alternative: Deploy Both on Railway

If you prefer to deploy both frontend and backend on Railway:

### Backend (same as above)
Follow Part 2 steps

### Frontend
1. Create a **new service** in the same Railway project
2. Set:
   - **Root Directory**: `/frontend`
   - **Build Command**: `npm install && npm run build`
   - **Start Command**: `npm install -g serve && serve -s build -p $PORT`
3. Add environment variable:
   - `REACT_APP_API_URL` = Your backend Railway URL
4. Generate domain

---

## 💰 Cost Breakdown

### Free Tier:
- **Railway**: $5 free credit monthly (enough for hobby projects)
- **Vercel**: Unlimited for personal projects
- **Total**: ₹0 - ₹400/month

### Production Ready:
- **Railway Pro**: $5/month (~₹400)
- **Vercel Pro**: Free for frontend
- **Custom Domain**: ₹500/year
- **Total**: ~₹500-600/month

---

## 🐛 Troubleshooting

### Issue: "Failed to fetch" or CORS error
**Solution**: Check that your backend is running and `REACT_APP_API_URL` matches your Railway backend URL exactly.

### Issue: Frontend shows blank page
**Solution**: 
1. Check browser console for errors
2. Verify `REACT_APP_API_URL` is set correctly in Vercel
3. Redeploy frontend after adding the environment variable

### Issue: File upload fails
**Solution**:
1. Ensure backend is accepting file uploads (check Railway logs)
2. File must be CSV or Excel format
3. Check column names match expected format

### Issue: Database doesn't persist after restart
**Solution**: Add a volume in Railway settings to persist SQLite database

---

## 🔄 Updating Your Deployment

Whenever you make changes:

```bash
# Commit your changes
git add .
git commit -m "Description of changes"
git push

# Both Railway and Vercel will auto-deploy! 🎉
```

---

## 📱 Next Steps After Deployment

1. **Custom Domain** (Optional):
   - Buy a domain from Namecheap/GoDaddy (~₹500/year)
   - Add it in Vercel settings
   - Your URL becomes: `https://yourbrand.com`

2. **Add Authentication** (Recommended for production):
   - Use Clerk.com or Auth0
   - Protect your dashboard

3. **Set up Monitoring**:
   - Railway provides basic logs
   - Consider adding Sentry for error tracking

4. **Backup Your Database**:
   - Download SQLite file regularly from Railway
   - Or migrate to PostgreSQL for auto-backups

---

## 🎉 You're Live!

Share your dashboard URL with your first customers and start collecting feedback!

**Need help?** Check the main README.md or create an issue on GitHub.

---

**Pro Tip**: Give your first 5 customers free access in exchange for detailed feedback. This will help you improve the product before scaling!
