# STEMify Auth - Free Hosting (Render + Supabase)

**100% FREE** authentication system with automatic student ID generation.

## 🆓 Free Services Used

1. **Render.com** - Free hosting (sleeps after 15 min, wakes on request)
2. **Supabase** - Free PostgreSQL database (500MB free)

## 🚀 Quick Setup (5 minutes)

### Step 1: Create Supabase Database (FREE)

1. Go to [supabase.com](https://supabase.com) → Sign up (free)
2. Create a new project
3. Go to **SQL Editor** → Run this SQL:

```sql
-- Create users table
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  student_id VARCHAR(50) UNIQUE NOT NULL,
  name VARCHAR(255) NOT NULL,
  number VARCHAR(50) NOT NULL,
  parent_name VARCHAR(255) NOT NULL,
  parent_number VARCHAR(50) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,
  school VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Create index for faster lookups
CREATE INDEX idx_email ON users(email);
CREATE INDEX idx_student_id ON users(student_id);
```

4. **IMPORTANT:** Go to **Settings** → **API** → Copy:
   - **Project URL** (SUPABASE_URL)
   - **anon public key** (SUPABASE_ANON_KEY)

5. **Keep RLS DISABLED** (Row Level Security should be OFF)

### Step 2: Deploy to Render.com (FREE)

1. Push this code to GitHub
2. Go to [render.com](https://render.com) → Sign up (free)
3. Click **New** → **Web Service**
4. Connect your GitHub repository
5. Configure:
   - **Name:** `stemify-auth`
   - **Runtime:** `Node`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Instance Type:** Free
6. **Environment Variables** (Add):
   - `SUPABASE_URL` = your Supabase project URL
   - `SUPABASE_ANON_KEY` = your Supabase anon key
   - `JWT_SECRET` = any random secret (e.g., `my-secret-key-123`)
   - `ADMIN_KEY` = your admin key (e.g., `admin-stemify-2024`)
7. Click **Create Web Service**

**Done!** You'll get a URL like: `https://stemify-auth.onrender.com`

## 📝 API Endpoints

### Sign Up
```
POST https://your-app.onrender.com/api/signup
Body: { name, number, parentName, parentNumber, email, password, school }
Response: { success, token, user: { studentId, name, email, school } }
```

### Sign In
```
POST https://your-app.onrender.com/api/signin
Body: { email, password }
Response: { success, token, user: { studentId, name, email, school } }
```

### Admin: View All Students
```
GET https://your-app.onrender.com/api/admin/students?adminKey=admin-stemify-2024
Response: { success, count, students: [...] }
```

## 🎓 Student ID Format

- **Format:** `STEM-YYYYMMDD-XXXXXX`
- **Example:** `STEM-20240207-A3B9K2`
- Automatically generated on signup
- Unique for each student

## 🔐 Admin Access

Default admin key: `admin-stemify-2024`

Change it by setting `ADMIN_KEY` environment variable in Render.

## ✅ Why Render + Supabase?

- ✅ **100% FREE** - No credit card needed
- ✅ **Easy setup** - 5 minutes
- ✅ **No local server** - Everything in the cloud
- ✅ **Automatic student IDs** - Generated on signup
- ✅ **Admin dashboard** - View all students
- ✅ **Reliable** - Render and Supabase are very stable
- ✅ **Simple** - Standard Express.js server (no serverless complexity)

## 📱 Update Your Frontend

Change your `signin.html` API URL to:
```javascript
const API_BASE = 'https://your-app.onrender.com';
```

## ⚠️ Important Notes

- **Render free tier:** App may sleep after 15 min of no traffic; first request can take 30–60 seconds to wake.
- **Supabase RLS:** Keep Row Level Security **DISABLED** for this setup.
- **CORS:** Already configured to allow all origins.

That's it! 🎉
