# Supabase Setup Guide

## Row Level Security (RLS) - Important!

### ⚠️ DO NOT Enable RLS Without Policies!

If you enable RLS without creating policies, your API will **stop working** because:
- Your API uses the Supabase "anon" (anonymous) key
- With RLS enabled, anonymous users can't access data
- You need to create policies first

## Option 1: Keep RLS Disabled (Recommended for Now)

**For your current setup, keep RLS DISABLED** because:
- Your API handles authentication (JWT tokens)
- Passwords are hashed
- The API key is server-side only
- Simpler setup

**Steps:**
1. Go to Supabase Dashboard
2. Click on your `users` table
3. Go to "Policies" tab
4. Make sure RLS is **DISABLED** (toggle should be OFF)

## Option 2: Enable RLS with Policies (More Secure)

If you want extra security, enable RLS and create these policies:

### Step 1: Enable RLS
1. Go to Table Editor → `users` table
2. Click "Policies" tab
3. Enable RLS (toggle ON)

### Step 2: Create Policies

Go to SQL Editor and run these commands:

```sql
-- Policy 1: Allow INSERT (signup) for anonymous users
CREATE POLICY "Allow anonymous signup"
ON users
FOR INSERT
TO anon
WITH CHECK (true);

-- Policy 2: Allow SELECT for authenticated users (via service role)
-- This allows your API to read users
CREATE POLICY "Allow service role to read users"
ON users
FOR SELECT
TO service_role
USING (true);

-- Policy 3: Allow UPDATE for service role (if needed)
CREATE POLICY "Allow service role to update users"
ON users
FOR UPDATE
TO service_role
USING (true);
```

**Important:** If you use RLS, you'll need to use the **service_role** key instead of **anon** key in your API!

## Current Setup (RLS Disabled)

Your current setup uses:
- **anon key** - Works with RLS disabled
- API handles authentication
- Simpler and works immediately

## Recommendation

**For now: Keep RLS DISABLED**

Reasons:
1. ✅ Your API already handles authentication
2. ✅ Passwords are hashed (secure)
3. ✅ API key is server-side (not exposed to clients)
4. ✅ Simpler setup
5. ✅ Works immediately

You can enable RLS later when you need more advanced security features.

## How to Check RLS Status

1. Go to Supabase Dashboard
2. Click "Table Editor"
3. Select `users` table
4. Click "Policies" tab
5. Check if RLS toggle is ON or OFF

**If OFF:** ✅ Good, your API will work
**If ON:** ⚠️ You need to create policies or disable it

