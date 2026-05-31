# Testing Authentication Locally

Follow these steps to test the complete authentication system locally.

## Prerequisites

1. **Backend (Cloudflare Worker)** must be running
2. **Frontend (Vite)** must be running
3. **Database migrations** must be applied
4. **JWT_SECRET** must be configured

## Step 1: Setup Backend

### 1.1 Navigate to backend directory
```bash
cd C:\sentence-generator-worker
```

### 1.2 Run database migrations
```bash
# Apply users table migration
npx wrangler d1 execute sentence-generator-db --local --file=./migrations/0002_create_users_table.sql

# Apply sentence history table migration
npx wrangler d1 execute sentence-generator-db --local --file=./migrations/0003_create_sentence_history_table.sql
```

### 1.3 Set JWT Secret
Add to `wrangler.toml`:
```toml
[vars]
JWT_SECRET = "your-local-development-secret-key-min-32-chars"
```

Or generate a secure one:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### 1.4 Start the backend
```bash
npm run dev
```

Backend should be running on `http://localhost:8787`

## Step 2: Setup Frontend

### 2.1 Navigate to frontend directory
```bash
cd C:\sentence-generator
```

### 2.2 Start the frontend
```bash
npm run dev
```

Frontend should be running on `http://localhost:5173`

## Step 3: Test Authentication Flow

### 3.1 Open the app
Navigate to `http://localhost:5173`

### 3.2 Click "Login" button
- Located in the top-right corner
- Should display the login form

### 3.3 Create an account
Since there are no users yet, you need to sign up first:

**Option 1: Use the backend API directly**
```bash
curl -X POST http://localhost:8787/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123","name":"Test User"}'
```

**Option 2: Add a signup form** (currently shows console.log)
- Click "Sign up" link (currently just logs to console)
- You'll need to implement a signup form or use the API directly

### 3.4 Login with credentials
- Email: `test@example.com`
- Password: `password123`
- Click "SIGN IN"

### 3.5 Verify login success
After successful login, you should see:
- "Welcome, test@example.com" in the top-right
- "Logout" button appears
- Login form disappears

### 3.6 Generate a sentence
- Go to Dashboard tab
- Select a noun and verb
- Click "Generate Sentence"
- The sentence should be saved to your history automatically

### 3.7 View history
- Click the "History" tab in navigation
- You should see your generated sentences
- Try deleting a sentence
- Try clearing all history

### 3.8 Logout
- Click "Logout" button
- You should be logged out
- History tab should show "Please log in to view your sentence history"

## Step 4: Verify Backend Data

### 4.1 Check users table
```bash
npx wrangler d1 execute sentence-generator-db --local --command "SELECT * FROM users"
```

### 4.2 Check sentence history
```bash
npx wrangler d1 execute sentence-generator-db --local --command "SELECT * FROM sentence_history"
```

## Troubleshooting

### Backend not responding
- Check if backend is running on port 8787
- Check console for errors
- Verify database migrations were applied

### Login fails
- Check browser console for errors
- Verify JWT_SECRET is set in wrangler.toml
- Check backend logs for authentication errors

### History not loading
- Verify you're logged in (check for auth token in localStorage)
- Check network tab for API calls
- Verify backend is returning data

### CORS errors
- Backend already has CORS headers configured
- If you see CORS errors, check the backend index.ts file

## API Endpoints Available

- `POST /api/auth/signup` - Create new account
- `POST /api/auth/login` - Login
- `GET /api/auth/me` - Get current user (requires auth)
- `POST /api/auth/logout` - Logout
- `GET /api/history` - Get user's sentence history (requires auth)
- `DELETE /api/history/:id` - Delete specific history item (requires auth)
- `DELETE /api/history` - Clear all history (requires auth)
- `POST /api/generate-sentence` - Generate sentence (saves to history if authenticated)

## Features to Test

- [x] Login with email/password
- [x] Logout
- [x] View user email in header
- [x] Generate sentences while logged in
- [x] Auto-save sentences to history
- [x] View sentence history
- [x] Delete individual history items
- [x] Clear all history
- [x] Generate sentences without login (not saved)
- [x] Protected history tab (requires login)

## Next Steps

1. Implement signup form in the UI
2. Add OAuth (Google/GitHub) integration
3. Add password reset functionality
4. Add user profile page
5. Deploy to production

Enjoy testing! 🎉
