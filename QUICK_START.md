# Quick Start - Deploy Your App in 10 Minutes

## 🚀 Fastest Way: Render.com

### Step 1: Push to GitHub (5 minutes)

1. **Create GitHub account** at [github.com](https://github.com)
2. **Create new repository** (make it Public)
3. **Push your code:**

```powershell
git init
git add .
git commit -m "Production ready"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main
```

### Step 2: Deploy on Render (5 minutes)

1. **Go to [render.com](https://render.com)** and sign up with GitHub
2. **Click "New +" → "Web Service"**
3. **Connect your GitHub repository**
4. **Configure:**
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `gunicorn app:app`

5. **Add Environment Variables:**
   - `SECRET_KEY` = Generate one: `python -c "import secrets; print(secrets.token_hex(32))"`
   - `FLASK_ENV` = `production`
   - `FLASK_DEBUG` = `False`
   - `SESSION_COOKIE_SECURE` = `True`
   - `USE_HTTPS` = `True`
   - `MAIL_USERNAME` = Your Gmail
   - `MAIL_PASSWORD` = Gmail App Password (see below)
   - `MAIL_DEFAULT_SENDER` = Your Gmail

6. **Add PostgreSQL Database:**
   - Click "New +" → "PostgreSQL"
   - Select "Free" plan
   - Copy the "Internal Database URL"
   - Go back to Web Service → Environment
   - Add: `DATABASE_URL` = (paste the URL)

7. **Click "Create Web Service"**

**Done!** Your app is live at `https://your-app-name.onrender.com`

---

## 📧 Gmail App Password Setup

1. Go to [Google Account](https://myaccount.google.com)
2. Security → 2-Step Verification (enable if not enabled)
3. Security → App passwords
4. Generate new app password for "Mail"
5. Copy the 16-character password
6. Use this password in `MAIL_PASSWORD` (not your regular Gmail password)

---

## ✅ Checklist

- [ ] Code pushed to GitHub
- [ ] Render account created
- [ ] Web service deployed
- [ ] PostgreSQL database created
- [ ] Environment variables set
- [ ] Gmail app password configured
- [ ] App is accessible online

---

## 🆘 Need Help?

See [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) for detailed instructions and troubleshooting.

---

## 🔒 Security Reminders

- ✅ Never commit `.env` file to GitHub
- ✅ Use strong SECRET_KEY
- ✅ Use Gmail App Password (not regular password)
- ✅ Keep DATABASE_URL secret

---

**That's it! Your app is now on the internet! 🎉**

