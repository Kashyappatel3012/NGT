# Complete Deployment Guide - Free Hosting Options

This guide will walk you through deploying your Flask web application to the internet for **FREE** with minimal setup.

## Table of Contents
1. [Pre-Deployment Checklist](#pre-deployment-checklist)
2. [Option 1: Render.com (Recommended - Easiest)](#option-1-rendercom-recommended---easiest)
3. [Option 2: Railway.app](#option-2-railwayapp)
4. [Option 3: Fly.io](#option-3-flyio)
5. [Option 4: PythonAnywhere (Free Tier)](#option-4-pythonanywhere-free-tier)
6. [Post-Deployment Configuration](#post-deployment-configuration)

---

## Pre-Deployment Checklist

Before deploying, ensure you have:

- [x] Removed all unnecessary files (✅ Done)
- [x] Created `.gitignore` file (✅ Done)
- [ ] Updated `SECRET_KEY` in environment variables
- [ ] Updated email configuration
- [ ] Tested the application locally
- [ ] Created a Git repository (GitHub account)

### Step 1: Create a GitHub Account and Repository

1. Go to [GitHub.com](https://github.com) and create a free account
2. Click the "+" icon → "New repository"
3. Name it (e.g., `ntp33-app`)
4. Make it **Public** (required for free hosting)
5. Click "Create repository"

### Step 2: Push Your Code to GitHub

**On Windows (PowerShell):**

```powershell
# Initialize git repository (if not already done)
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit - Production ready"

# Add your GitHub repository as remote (replace YOUR_USERNAME and REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git

# Push to GitHub
git branch -M main
git push -u origin main
```

**If you get authentication errors:**
- Use GitHub Personal Access Token instead of password
- Go to GitHub → Settings → Developer settings → Personal access tokens → Generate new token
- Use the token as password when pushing

---

## Option 1: Render.com (Recommended - Easiest)

**Why Render?** Free tier, automatic HTTPS, easy database setup, auto-deploy from GitHub.

### Step-by-Step Instructions:

#### Step 1: Sign Up
1. Go to [render.com](https://render.com)
2. Click "Get Started for Free"
3. Sign up with your GitHub account (recommended)

#### Step 2: Create a New Web Service
1. Click "New +" → "Web Service"
2. Connect your GitHub repository
3. Select your repository (`ntp33-app`)

#### Step 3: Configure Your Service
- **Name:** `ntp33-app` (or any name you like)
- **Environment:** `Python 3`
- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `gunicorn app:app` (we'll add gunicorn to requirements)

#### Step 4: Add Environment Variables
Click "Environment" tab and add:

```
FLASK_ENV=production
FLASK_DEBUG=False
SECRET_KEY=your-super-secret-random-key-here-generate-one
SESSION_COOKIE_SECURE=True
USE_HTTPS=True
MAIL_SERVER=smtp.gmail.com
MAIL_PORT=587
MAIL_USE_TLS=True
MAIL_USERNAME=your-email@gmail.com
MAIL_PASSWORD=your-gmail-app-password
MAIL_DEFAULT_SENDER=your-email@gmail.com
```

**To generate SECRET_KEY:**
```python
import secrets
print(secrets.token_hex(32))
```

**For Gmail App Password:**
1. Go to Google Account → Security
2. Enable 2-Step Verification
3. Go to App passwords → Generate
4. Use that password (not your regular Gmail password)

#### Step 5: Add PostgreSQL Database (Free)
1. Click "New +" → "PostgreSQL"
2. Name it `ntp33-db`
3. Select "Free" plan
4. Copy the **Internal Database URL**
5. Go back to your Web Service → Environment
6. Add: `DATABASE_URL=paste-the-internal-database-url-here`

#### Step 6: Update requirements.txt
Add `gunicorn` to your `requirements.txt`:

```
gunicorn>=21.2.0
```

#### Step 7: Deploy
1. Click "Create Web Service"
2. Wait 5-10 minutes for first deployment
3. Your app will be live at: `https://your-app-name.onrender.com`

**That's it!** Your app is now live on the internet!

---

## Option 2: Railway.app

**Why Railway?** Simple, modern interface, free credits monthly.

### Step-by-Step Instructions:

#### Step 1: Sign Up
1. Go to [railway.app](https://railway.app)
2. Click "Start a New Project"
3. Sign up with GitHub

#### Step 2: Deploy from GitHub
1. Click "New Project" → "Deploy from GitHub repo"
2. Select your repository
3. Railway will auto-detect Python

#### Step 3: Add PostgreSQL Database
1. Click "New" → "Database" → "Add PostgreSQL"
2. Railway automatically creates `DATABASE_URL` environment variable

#### Step 4: Configure Environment Variables
Click on your service → "Variables" tab, add:

```
FLASK_ENV=production
FLASK_DEBUG=False
SECRET_KEY=your-secret-key-here
SESSION_COOKIE_SECURE=True
USE_HTTPS=True
MAIL_SERVER=smtp.gmail.com
MAIL_PORT=587
MAIL_USE_TLS=True
MAIL_USERNAME=your-email@gmail.com
MAIL_PASSWORD=your-gmail-app-password
MAIL_DEFAULT_SENDER=your-email@gmail.com
```

#### Step 5: Update Start Command
In "Settings" → "Deploy", set:
- **Start Command:** `gunicorn app:app --bind 0.0.0.0:$PORT`

#### Step 6: Deploy
Railway auto-deploys on every git push!

---

## Option 3: Fly.io

**Why Fly.io?** Good free tier, global edge network.

### Step-by-Step Instructions:

#### Step 1: Install Fly CLI
**Windows (PowerShell as Admin):**
```powershell
powershell -Command "iwr https://fly.io/install.ps1 -useb | iex"
```

#### Step 2: Sign Up
```powershell
fly auth signup
```

#### Step 3: Create Fly App
```powershell
cd C:\Users\patel\OneDrive\Desktop\NTP33
fly launch
```
- Choose app name
- Select region (choose closest to you)
- Don't create Postgres yet (we'll do it separately)

#### Step 4: Create PostgreSQL Database
```powershell
fly postgres create --name ntp33-db
fly postgres attach ntp33-db
```

#### Step 5: Create fly.toml
Create `fly.toml` in your project root:

```toml
app = "your-app-name"
primary_region = "iad"

[build]

[env]
  FLASK_ENV = "production"
  FLASK_DEBUG = "False"
  SESSION_COOKIE_SECURE = "True"
  USE_HTTPS = "True"

[http_service]
  internal_port = 5000
  force_https = true
  auto_stop_machines = true
  auto_start_machines = true
  min_machines_running = 0
  processes = ["app"]

[[vm]]
  memory_mb = 256
  cpu_kind = "shared"
  cpus = 1
```

#### Step 6: Create Procfile
Create `Procfile` in your project root:

```
web: gunicorn app:app --bind 0.0.0.0:5000
```

#### Step 7: Set Secrets
```powershell
fly secrets set SECRET_KEY=your-secret-key-here
fly secrets set MAIL_USERNAME=your-email@gmail.com
fly secrets set MAIL_PASSWORD=your-gmail-app-password
fly secrets set MAIL_DEFAULT_SENDER=your-email@gmail.com
```

#### Step 8: Deploy
```powershell
fly deploy
```

Your app will be at: `https://your-app-name.fly.dev`

---

## Option 4: PythonAnywhere (Free Tier)

**Why PythonAnywhere?** Simple, beginner-friendly, but limited free tier.

### Step-by-Step Instructions:

#### Step 1: Sign Up
1. Go to [pythonanywhere.com](https://www.pythonanywhere.com)
2. Create a free "Beginner" account

#### Step 2: Upload Your Code
1. Go to "Files" tab
2. Upload your project files (or use Git)
3. Or use "Bash" console to clone from GitHub:
```bash
git clone https://github.com/YOUR_USERNAME/REPO_NAME.git
```

#### Step 3: Install Dependencies
1. Open "Bash" console
2. Navigate to your project:
```bash
cd REPO_NAME
pip3.10 install --user -r requirements.txt
```

#### Step 4: Configure Web App
1. Go to "Web" tab
2. Click "Add a new web app"
3. Choose "Flask"
4. Select Python 3.10
5. Enter path: `/home/YOUR_USERNAME/REPO_NAME/app.py`

#### Step 5: Set Environment Variables
In "Web" tab → "Environment variables", add:
```
FLASK_ENV=production
FLASK_DEBUG=False
SECRET_KEY=your-secret-key
SESSION_COOKIE_SECURE=True
USE_HTTPS=True
MAIL_SERVER=smtp.gmail.com
MAIL_PORT=587
MAIL_USE_TLS=True
MAIL_USERNAME=your-email@gmail.com
MAIL_PASSWORD=your-gmail-app-password
MAIL_DEFAULT_SENDER=your-email@gmail.com
```

#### Step 6: Reload Web App
Click the green "Reload" button

Your app will be at: `https://YOUR_USERNAME.pythonanywhere.com`

**Note:** Free tier has limitations (limited requests, no custom domain, sleeps after inactivity)

---

## Post-Deployment Configuration

### 1. Update app.py for Production Database

Your app currently uses SQLite. For production, you should update `app.py` to support PostgreSQL via environment variables. Add this code after line 228 in `app.py`:

```python
# Database configuration - Support PostgreSQL in production
database_url = os.environ.get('DATABASE_URL')
if database_url:
    # Render/Railway/Fly.io provide DATABASE_URL
    # Replace postgres:// with postgresql:// for SQLAlchemy
    if database_url.startswith('postgres://'):
        database_url = database_url.replace('postgres://', 'postgresql://', 1)
    app.config['SQLALCHEMY_DATABASE_URI'] = database_url
    print("✅ Using PostgreSQL database (Production mode)")
else:
    # Fallback to SQLite for development
    app.config['SQLALCHEMY_DATABASE_URI'] = f'sqlite:///{db_path}'
    print("✅ Using SQLite database (Development mode)")
```

### 2. Update SECRET_KEY in app.py

Change line 210 in `app.py`:

```python
app.config['SECRET_KEY'] = os.environ.get('SECRET_KEY', 'your-secret-key-here')
```

### 3. Update Email Configuration

Change lines 246-251 in `app.py`:

```python
app.config['MAIL_SERVER'] = os.environ.get('MAIL_SERVER', 'smtp.gmail.com')
app.config['MAIL_PORT'] = int(os.environ.get('MAIL_PORT', 587))
app.config['MAIL_USE_TLS'] = os.environ.get('MAIL_USE_TLS', 'True').lower() == 'true'
app.config['MAIL_USERNAME'] = os.environ.get('MAIL_USERNAME', '')
app.config['MAIL_PASSWORD'] = os.environ.get('MAIL_PASSWORD', '')
app.config['MAIL_DEFAULT_SENDER'] = os.environ.get('MAIL_DEFAULT_SENDER', '')
```

### 4. Add gunicorn to requirements.txt

Add this line to `requirements.txt`:
```
gunicorn>=21.2.0
```

### 5. Create Procfile (for some platforms)

Create `Procfile` in project root:
```
web: gunicorn app:app --bind 0.0.0.0:$PORT
```

---

## Quick Comparison

| Platform | Free Tier | Database | HTTPS | Custom Domain | Best For |
|----------|-----------|----------|-------|---------------|----------|
| **Render** | ✅ Yes | ✅ Free PostgreSQL | ✅ Auto | ✅ Yes | Beginners |
| **Railway** | ✅ $5 credit/month | ✅ Free PostgreSQL | ✅ Auto | ✅ Yes | Modern apps |
| **Fly.io** | ✅ Generous | ✅ Paid (or external) | ✅ Auto | ✅ Yes | Global apps |
| **PythonAnywhere** | ✅ Limited | ❌ SQLite only | ✅ Auto | ❌ No | Simple apps |

---

## Troubleshooting

### App won't start
- Check logs in your hosting platform
- Ensure `gunicorn` is in `requirements.txt`
- Verify all environment variables are set

### Database errors
- Ensure `DATABASE_URL` is set correctly
- Check database is running (for PostgreSQL)
- Verify database migrations ran

### Email not working
- Use Gmail App Password (not regular password)
- Enable 2-Step Verification in Google Account
- Check SMTP settings in environment variables

### 500 Internal Server Error
- Check application logs
- Verify SECRET_KEY is set
- Ensure all required environment variables are configured

---

## Security Checklist

- [ ] Changed default SECRET_KEY
- [ ] Using HTTPS (automatic on all platforms above)
- [ ] SESSION_COOKIE_SECURE=True
- [ ] Using environment variables (not hardcoded secrets)
- [ ] Database credentials are secure
- [ ] Email credentials are secure

---

## Next Steps After Deployment

1. **Test your application** - Visit your live URL and test all features
2. **Set up monitoring** - Most platforms provide basic monitoring
3. **Backup database** - Set up regular backups
4. **Custom domain** (optional) - Connect your own domain name
5. **SSL Certificate** - Usually automatic, but verify it's active

---

## Need Help?

- Check platform documentation
- Review application logs
- Test locally first
- Verify all environment variables

**Good luck with your deployment! 🚀**

