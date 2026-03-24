# 🚀 Deployment Guide — Movie Booking App

## Architecture
| Layer | Platform | Cost |
|-------|----------|------|
| Database | MongoDB Atlas | Free |
| Backend | Render.com | Free |
| Frontend | Vercel | Free |

---

## Step 1: Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/movie-booking-app.git
git push -u origin main
```

---

## Step 2: Deploy Backend on Render

1. Go to https://render.com → New → Web Service
2. Connect your GitHub repo
3. Set **Root Directory** → `backend`
4. Set **Build Command** → `npm install`
5. Set **Start Command** → `npm start`
6. Add these Environment Variables:

| Key | Value |
|-----|-------|
| `MONGO_URI` | `mongodb+srv://naranishivaprasad909_db_user:Shiva%40123@travelplanner.cm3yhly.mongodb.net/movieDB?retryWrites=true&w=majority&appName=travelplanner` |
| `JWT_SECRET` | `shiva_super_secure_random_982374982374` |
| `JWT_EXPIRES_IN` | `7d` |
| `BOOKING_EXPIRE_MINUTES` | `15` |
| `FRONTEND_URL` | *(fill in after Vercel deploy)* |

7. Click **Deploy** → wait ~2 mins
8. Copy your Render URL: `https://movie-booking-backend.onrender.com`

---

## Step 3: Deploy Frontend on Vercel

1. Go to https://vercel.com → New Project → Import your repo
2. Set **Root Directory** → `frontend`
3. Add Environment Variable:

| Key | Value |
|-----|-------|
| `REACT_APP_API_URL` | `https://movie-booking-backend.onrender.com/api` |

4. Click **Deploy** → wait ~2 mins
5. Copy your Vercel URL: `https://movie-booking-app.vercel.app`

---

## Step 4: Connect Frontend → Backend (CORS)

1. Go back to **Render** → your backend → **Environment**
2. Update `FRONTEND_URL` → `https://movie-booking-app.vercel.app`
3. Render auto-redeploys

---

## Step 5: (Optional) Seed Sample Data

Run once locally to populate movies/shows:

```bash
cd backend
node seed.js
```

---

## ✅ Your app is live!

- Frontend: https://movie-booking-app.vercel.app
- Backend API: https://movie-booking-backend.onrender.com/api
- Health Check: https://movie-booking-backend.onrender.com/api/health
