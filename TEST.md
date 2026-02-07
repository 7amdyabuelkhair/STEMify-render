# How to Test STEMify API

## Method 1: Using Your Signin Page (Easiest)

1. **Make sure your local server is running:**
   ```bash
   cd "C:\Users\Ibrahim Abu El-Khair\Desktop\STEMify"
   python -m http.server 8000
   ```

2. **Open in browser:**
   ```
   http://localhost:8000/signin.html
   ```

3. **Test Sign Up:**
   - Click "Sign Up" button
   - Fill in all fields
   - Click "Sign Up"
   - Check browser console (F12) for response
   - Should see student ID in response

4. **Test Sign In:**
   - Use the email and password you just created
   - Click "Sign In"
   - Should redirect to index.html on success

## Method 2: Using Browser (Direct API Test)

### Test Sign Up:
Open in browser:
```
https://stemify-auth-jcmo8038a-hamdy-abu-el-khairs-projects.vercel.app/api
```

### Test Sign Up with Browser Console:
1. Open browser console (F12)
2. Run this code:
```javascript
fetch('https://stemify-auth-jcmo8038a-hamdy-abu-el-khairs-projects.vercel.app/api/signup', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    name: 'Test Student',
    number: '01234567890',
    parentName: 'Test Parent',
    parentNumber: '01234567891',
    email: 'test@example.com',
    password: 'test123',
    school: 'Cairo: STEM 6-October School'
  })
})
.then(res => res.json())
.then(data => console.log('Response:', data))
.catch(err => console.error('Error:', err));
```

### Test Sign In:
```javascript
fetch('https://stemify-auth-jcmo8038a-hamdy-abu-el-khairs-projects.vercel.app/api/signin', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: 'test@example.com',
    password: 'test123'
  })
})
.then(res => res.json())
.then(data => console.log('Response:', data))
.catch(err => console.error('Error:', err));
```

## Method 3: Using curl (Command Line)

### Test Sign Up:
```bash
curl -X POST https://stemify-auth-jcmo8038a-hamdy-abu-el-khairs-projects.vercel.app/api/signup \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"Test Student\",\"number\":\"01234567890\",\"parentName\":\"Test Parent\",\"parentNumber\":\"01234567891\",\"email\":\"test@example.com\",\"password\":\"test123\",\"school\":\"Cairo: STEM 6-October School\"}"
```

### Test Sign In:
```bash
curl -X POST https://stemify-auth-jcmo8038a-hamdy-abu-el-khairs-projects.vercel.app/api/signin \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"test@example.com\",\"password\":\"test123\"}"
```

### Test Admin (View All Students):
```bash
curl "https://stemify-auth-jcmo8038a-hamdy-abu-el-khairs-projects.vercel.app/api/admin/students?adminKey=admin-stemify-2024"
```

## Method 4: Using Postman or Thunder Client

1. **Install Postman** (or Thunder Client extension in VS Code)

2. **Create a new request:**
   - Method: POST
   - URL: `https://stemify-auth-jcmo8038a-hamdy-abu-el-khairs-projects.vercel.app/api/signup`
   - Headers: `Content-Type: application/json`
   - Body (raw JSON):
   ```json
   {
     "name": "Test Student",
     "number": "01234567890",
     "parentName": "Test Parent",
     "parentNumber": "01234567891",
     "email": "test@example.com",
     "password": "test123",
     "school": "Cairo: STEM 6-October School"
   }
   ```

3. **Click Send** - You should see the response with student ID

## Method 5: Test Admin Endpoint (View All Students)

Open in browser:
```
https://stemify-auth-jcmo8038a-hamdy-abu-el-khairs-projects.vercel.app/api/admin/students?adminKey=admin-stemify-2024
```

You should see a JSON list of all registered students with their IDs.

## Expected Responses

### Successful Sign Up:
```json
{
  "success": true,
  "message": "Account created successfully",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "studentId": "STEM-20240207-A3B9K2",
    "name": "Test Student",
    "email": "test@example.com",
    "school": "Cairo: STEM 6-October School"
  }
}
```

### Successful Sign In:
```json
{
  "success": true,
  "message": "Signed in successfully",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "studentId": "STEM-20240207-A3B9K2",
    "name": "Test Student",
    "email": "test@example.com",
    "school": "Cairo: STEM 6-October School"
  }
}
```

## Troubleshooting

1. **CORS Error:** Make sure you're testing from `http://localhost:8000` (not file://)
2. **404 Error:** Check that the API URL is correct
3. **500 Error:** Check Vercel logs and Supabase connection
4. **Email already exists:** Try a different email address

