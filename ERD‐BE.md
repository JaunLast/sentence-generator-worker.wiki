# Sentence Generator - Complete Demo Preparation Guide

A comprehensive guide covering the full-stack AI-powered sentence generator application built with React, Cloudflare Workers, D1 Database, and Cloudflare AI.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture & Tech Stack](#architecture--tech-stack)
3. [Frontend Deep Dive](#frontend-deep-dive)
4. [Backend Deep Dive](#backend-deep-dive)
5. [Database & Migrations](#database--migrations)
6. [Authentication System](#authentication-system)
7. [AI Integration](#ai-integration)
8. [API Endpoints Reference](#api-endpoints-reference)
9. [Testing Strategy](#testing-strategy)
10. [Deployment & DevOps](#deployment--devops)
11. [Common Manager Questions & Answers](#common-manager-questions--answers)

---

## Project Overview

### What is the Sentence Generator?

A full-stack web application that generates creative sentences using AI. Users can:
- Select word types (nouns, verbs, adjectives, adverbs)
- Choose specific words from a curated database
- Generate AI-powered sentences using Cloudflare's LLaMA 3.1 model
- Save and view their sentence history
- Authenticate via email/password, Google OAuth, or GitHub OAuth

### Key Features
- ✅ **AI-Powered Generation**: Uses Cloudflare AI (LLaMA 3.1 8B Instruct)
- ✅ **Multi-Auth Support**: Email, Google OAuth, GitHub OAuth
- ✅ **Sentence History**: Persistent storage with user authentication
- ✅ **Word Database**: 400+ curated words across 4 categories
- ✅ **Responsive UI**: Modern React with TailwindCSS
- ✅ **Full Test Coverage**: 77 backend tests, comprehensive frontend tests
- ✅ **Production Ready**: Deployed on Cloudflare infrastructure

### Live URLs
- **Frontend**: https://sentence-generator-react.pages.dev
- **Backend API**: https://sentence-generator-worker.jaun98last.workers.dev

---

## Architecture & Tech Stack

### High-Level Architecture

```
┌─────────────────┐
│   React App     │ ← Frontend (Cloudflare Pages)
│  (TypeScript)   │
└────────┬────────┘
         │ HTTPS/REST
         ↓
┌─────────────────┐
│ Cloudflare      │ ← Backend (Cloudflare Workers)
│    Worker       │
└────┬───┬───┬────┘
     │   │   │
     ↓   ↓   ↓
   ┌───┐┌──┐┌────┐
   │D1 ││AI││Auth│ ← Services
   └───┘└──┘└────┘
```

### Technology Stack

**Frontend:**
- **React 19.2.5** - UI framework
- **TypeScript 6.0.2** - Type safety
- **Vite 8.0.10** - Build tool & dev server
- **TailwindCSS 3.4** - Styling
- **Lucide React** - Icons
- **Vitest** - Testing framework
- **Storybook** - Component documentation

**Backend:**
- **Cloudflare Workers** - Serverless compute
- **TypeScript 5.3.3** - Type safety
- **Wrangler 3.19** - Development & deployment CLI
- **D1 Database** - SQLite-based serverless database
- **Cloudflare AI** - LLaMA 3.1 8B Instruct model
- **Vitest** - Testing framework

**Infrastructure:**
- **Cloudflare Pages** - Frontend hosting
- **Cloudflare Workers** - Backend hosting
- **Cloudflare D1** - Database
- **Cloudflare AI** - AI inference
- **GitHub Actions** - CI/CD

---

## Frontend Deep Dive

### Project Structure

```
src/
├── components/          # React components
│   ├── BaseButton.tsx
│   ├── LoginForm.tsx
│   ├── SignupForm.tsx
│   ├── Navigation.tsx
│   ├── SentenceBuilder.tsx
│   ├── SentenceHistory.tsx
│   ├── SentencePreview.tsx
│   ├── SelectionGrid.tsx
│   └── WordDropdown.tsx
├── contexts/           # React Context providers
│   └── AuthContext.tsx
├── hooks/             # Custom React hooks
│   └── useWords.ts
├── services/          # API communication
│   └── api.ts
├── App.tsx           # Main application component
└── main.tsx          # Application entry point
```

### Key Concepts Explained

#### **What are React Hooks?**

Hooks are functions that let you use React features in functional components.

**Example: `useWords` Custom Hook**
```typescript
// src/hooks/useWords.ts
export const useWords = (partOfSpeech: 'noun' | 'verb' | 'adjective' | 'adverb') => {
  const [words, setWords] = useState<string[]>([]);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const fetchWords = async () => {
      const fetchedWords = await api.getWordsByPartOfSpeech(partOfSpeech);
      setWords(fetchedWords);
    };
    fetchWords();
  }, [partOfSpeech]);

  return { words, isLoading, error };
};
```

**What it does:**
- Fetches words from the API when component mounts
- Manages loading and error states
- Re-fetches when `partOfSpeech` changes
- Returns data for components to use

**Used in components like:**
```typescript
const { words, isLoading } = useWords('noun');
```

#### **What is React Context?**

Context provides a way to share data across components without passing props manually.

**Example: AuthContext**
```typescript
// Provides authentication state to entire app
const AuthContext = createContext<AuthContextType>();

export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState<User | null>(null);
  
  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
};

// Used in any component:
const { user, login } = useAuth();
```

**Benefits:**
- No prop drilling
- Global state management
- Centralized authentication logic

### Frontend-Backend Connection

#### **How They Connect:**

1. **API Service Layer** (`src/services/api.ts`)
   - Centralizes all API calls
   - Handles request/response formatting
   - Manages error handling

2. **Cloudflare Pages Function** (`functions/api/[[path]].ts`)
   - Proxies requests from frontend to backend
   - Adds CORS headers
   - Forwards authentication tokens

**Example Flow:**
```
User clicks "Generate" 
  → Component calls api.generateAISentence()
  → Fetch to /api/generate-sentence
  → Pages Function proxies to Worker
  → Worker processes with AI
  → Response back through proxy
  → Component displays result
```

#### **API Service Example:**
```typescript
// Frontend makes API calls like this:
const sentence = await api.generateAISentence({
  includeNoun: true,
  includeVerb: true,
  noun: "cat",
  verb: "jumps"
});
```

### Component Architecture

**Key Components:**

1. **SentenceBuilder** - Main sentence generation interface
2. **WordDropdown** - Selects specific words from database
3. **SentenceHistory** - Displays user's past sentences
4. **LoginForm/SignupForm** - Authentication UI
5. **Navigation** - App navigation and user menu

---

## Backend Deep Dive

### Project Structure

```
src/
├── index.ts           # Main Worker entry point & routing
├── AuthService.ts     # Authentication logic
├── HistoryService.ts  # Sentence history management
├── SentenceFactory.ts # Sentence generation logic
└── auth.ts           # JWT & password utilities

migrations/
├── 0001_create_tables.sql
├── 0002_create_users_table.sql
├── 0003_create_sentence_history_table.sql
└── seed.sql

tests/
├── api.contract.test.ts
├── migrations.test.ts
└── SentenceFactory.test.ts
```

### What are Handlers?

**Handlers** are functions that process HTTP requests and return responses.

**Example from `index.ts`:**
```typescript
// Login handler
if (path === '/api/auth/login' && request.method === 'POST') {
  const { email, password } = await request.json();
  
  // Validate input
  if (!email || !password) {
    return jsonResponse({ 
      success: false, 
      error: 'Email and password required' 
    }, 400);
  }
  
  // Process login
  const result = await authService.login(email, password);
  return jsonResponse({ success: true, data: result });
}
```

**Handler Responsibilities:**
- Parse request data
- Validate input
- Call service layer
- Format response
- Handle errors

### Service Layer Pattern

**Why Services?**
- Separates business logic from routing
- Reusable across multiple handlers
- Easier to test
- Better code organization

**Example Services:**

1. **AuthService** - User authentication
   - `signup()` - Create new user
   - `login()` - Authenticate user
   - `verifyToken()` - Validate JWT
   - `getUserById()` - Fetch user data

2. **HistoryService** - Sentence history
   - `createHistory()` - Save sentence
   - `getHistory()` - Fetch user history
   - `deleteHistory()` - Remove sentence

3. **SentenceFactory** - Word management
   - `getCategories()` - Fetch word categories
   - `getWords()` - Fetch words by category
   - `generate()` - Generate random sentence

### Request Flow Example

```
1. Client Request:
   POST /api/generate-sentence
   Body: { includeNoun: true, noun: "cat" }

2. Worker Receives:
   → index.ts routes to handler
   → Handler validates input
   → Handler calls AI service

3. AI Processing:
   → Constructs prompt
   → Calls Cloudflare AI
   → Gets generated sentence

4. Save to History:
   → HistoryService.createHistory()
   → Saves to D1 database

5. Response:
   ← { success: true, data: { sentence: "..." } }
```

---

## Database & Migrations

### What are Database Migrations?

**Migrations** are version-controlled database schema changes.

**Why Use Migrations?**
- Track database changes over time
- Apply changes consistently across environments
- Rollback if needed
- Team collaboration on schema

### Migration Files

**1. Create Tables (`0001_create_tables.sql`)**
```sql
CREATE TABLE IF NOT EXISTS Categories (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL UNIQUE,
    description TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS Words (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    word TEXT NOT NULL,
    category_id INTEGER NOT NULL,
    FOREIGN KEY (category_id) REFERENCES Categories(id)
);
```

**2. Create Users (`0002_create_users_table.sql`)**
```sql
CREATE TABLE IF NOT EXISTS Users (
    id TEXT PRIMARY KEY,
    email TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    name TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

**3. Create History (`0003_create_sentence_history_table.sql`)**
```sql
CREATE TABLE IF NOT EXISTS SentenceHistory (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    sentence TEXT NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES Users(id)
);
```

### How to Run Migrations

**Local Development:**
```bash
npm run db:migrate:local
```

**Production:**
```bash
npm run db:migrate
```

**What Happens:**
1. Wrangler reads migration files in order
2. Applies each migration to D1 database
3. Tracks which migrations have run
4. Skips already-applied migrations

### Database Schema

```
Categories (4 rows)
├── id: 1, name: "noun"
├── id: 2, name: "verb"
├── id: 3, name: "adjective"
└── id: 4, name: "adverb"

Words (400+ rows)
├── id, word, category_id
└── Example: { id: 1, word: "cat", category_id: 1 }

Users
├── id (UUID)
├── email
├── password_hash
└── name

SentenceHistory
├── id (UUID)
├── user_id (FK → Users)
├── sentence
└── created_at
```

---

## Authentication System

### How Authentication Works

**1. User Registration/Login Flow:**

```
User submits credentials
  ↓
Backend validates
  ↓
Hash password (bcrypt)
  ↓
Store in database
  ↓
Generate JWT token
  ↓
Return token to client
  ↓
Client stores in localStorage
  ↓
Include in future requests
```

### JWT (JSON Web Tokens)

**What is JWT?**
- Secure way to transmit user identity
- Self-contained (includes user data)
- Signed to prevent tampering

**JWT Structure:**
```
Header.Payload.Signature

Example:
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJ1c2VySWQiOiIxMjM0NTYiLCJleHAiOjE3MDB9.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

**Payload Contains:**
```json
{
  "userId": "uuid-here",
  "exp": 1700000000  // Expiration timestamp
}
```

### Authentication Methods

**1. Email/Password**
```typescript
// Signup
const passwordHash = await hashPassword(password);
await db.insert({ email, passwordHash });

// Login
const user = await db.findByEmail(email);
const valid = await verifyPassword(password, user.passwordHash);
if (valid) {
  const token = await generateToken(user.id);
  return { user, token };
}
```

**2. Google OAuth**
```
User clicks "Login with Google"
  → Redirect to Google
  → User authorizes
  → Google redirects back with code
  → Exchange code for access token
  → Fetch user info from Google
  → Create/find user in database
  → Generate JWT
  → Redirect to frontend with token
```

**3. GitHub OAuth**
- Similar flow to Google
- Uses GitHub's OAuth API
- Fetches user email and profile

### Protected Routes

**How to Protect API Endpoints:**
```typescript
// Extract token from Authorization header
const token = request.headers.get('Authorization')?.substring(7);

// Verify token
const payload = await authService.verifyToken(token);

// Get user
const user = await authService.getUserById(payload.userId);

// If no user, return 401 Unauthorized
if (!user) {
  return jsonResponse({ error: 'Unauthorized' }, 401);
}

// User is authenticated, proceed
```

### Frontend Auth State

**AuthContext manages:**
- Current user
- Login/logout functions
- Token storage
- OAuth redirects

**Usage in components:**
```typescript
const { user, isAuthenticated, login, logout } = useAuth();

if (!isAuthenticated) {
  return <LoginForm />;
}

return <Dashboard user={user} />;
```

---

## AI Integration

### Cloudflare AI Setup

**What is Cloudflare AI?**
- Serverless AI inference platform
- No GPU management needed
- Pay-per-use pricing
- Multiple models available

**Model Used:**
- **LLaMA 3.1 8B Instruct** (`@cf/meta/llama-3.1-8b-instruct`)
- Optimized for instruction following
- Good balance of quality and speed

### How AI Generation Works

**1. Configuration in `wrangler.toml`:**
```toml
[ai]
binding = "AI"
```

**2. Access in Worker:**
```typescript
export interface Env {
  AI: any;  // Cloudflare AI binding
}
```

**3. Generate Sentence:**
```typescript
const response = await env.AI.run('@cf/meta/llama-3.1-8b-instruct', {
  messages: [
    { 
      role: 'system', 
      content: 'You are a creative sentence generator.' 
    },
    { 
      role: 'user', 
      content: 'Generate a sentence with a noun and verb.' 
    }
  ],
  max_tokens: 100,
  temperature: 0.8  // Higher = more creative
});

const sentence = response.response.trim();
```

### Prompt Engineering

**Building Dynamic Prompts:**
```typescript
let prompt = 'Generate a creative sentence';

// Add word type requirements
if (includeNoun) prompt += ' that includes a noun';
if (includeVerb) prompt += ' and a verb';

// Add specific words
if (noun) prompt += ` using the noun "${noun}"`;
if (verb) prompt += ` using the verb "${verb}"`;

prompt += '. Only respond with the sentence, no explanations.';
```

**Example Prompts:**
- "Generate a creative sentence that includes a noun and a verb using the noun 'cat' and the verb 'jumps'."
- "Generate a creative sentence that includes an adjective and an adverb."

### AI Response Handling

```typescript
// Call AI
const aiResponse = await env.AI.run(model, config);

// Extract sentence
const sentence = aiResponse.response?.trim() || 'Failed to generate';

// Save to history (if user logged in)
if (user) {
  await historyService.createHistory(user.id, sentence, options);
}

// Return to client
return jsonResponse({ 
  success: true, 
  data: { sentence } 
});
```

---

## API Endpoints Reference

### Authentication Endpoints

**POST /api/auth/signup**
```json
Request:
{
  "email": "user@example.com",
  "password": "securepass123",
  "name": "John Doe"
}

Response:
{
  "success": true,
  "data": {
    "user": { "id": "...", "email": "...", "name": "..." },
    "token": "jwt-token-here"
  }
}
```

**POST /api/auth/login**
```json
Request:
{
  "email": "user@example.com",
  "password": "securepass123"
}

Response:
{
  "success": true,
  "data": {
    "user": { "id": "...", "email": "..." },
    "token": "jwt-token-here"
  }
}
```

**GET /api/auth/me**
```
Headers: Authorization: Bearer <token>

Response:
{
  "success": true,
  "data": {
    "id": "...",
    "email": "...",
    "name": "..."
  }
}
```

**GET /api/auth/google**
- Redirects to Google OAuth

**GET /auth/google/callback**
- Handles Google OAuth callback
- Redirects to frontend with token

**GET /api/auth/github**
- Redirects to GitHub OAuth

**GET /api/auth/github/callback**
- Handles GitHub OAuth callback
- Redirects to frontend with token

### Sentence Generation

**POST /api/generate-sentence**
```json
Request:
{
  "includeNoun": true,
  "includeVerb": true,
  "noun": "cat",
  "verb": "jumps"
}

Response:
{
  "success": true,
  "data": {
    "sentence": "The agile cat jumps gracefully over the fence."
  }
}
```

### Word & Category Endpoints

**GET /api/categories**
```json
Response:
{
  "success": true,
  "data": [
    { "id": 1, "name": "noun" },
    { "id": 2, "name": "verb" },
    { "id": 3, "name": "adjective" },
    { "id": 4, "name": "adverb" }
  ]
}
```

**GET /api/words?category_id=1**
```json
Response:
{
  "success": true,
  "data": [
    { "id": 1, "word": "cat", "category_id": 1 },
    { "id": 2, "word": "dog", "category_id": 1 }
  ]
}
```

### History Endpoints

**GET /api/history**
```
Headers: Authorization: Bearer <token>

Response:
{
  "success": true,
  "data": {
    "history": [
      {
        "id": "...",
        "sentence": "The cat jumps.",
        "created_at": "2024-01-01T12:00:00Z"
      }
    ]
  }
}
```

**DELETE /api/history/:id**
```
Headers: Authorization: Bearer <token>

Response:
{
  "success": true
}
```

---

## Testing Strategy

### Backend Testing (77 Tests)

**Test Files:**
1. `api.contract.test.ts` - API endpoint contracts
2. `migrations.test.ts` - Database migrations
3. `SentenceFactory.test.ts` - Sentence generation logic

**Test Coverage:**
- ✅ API endpoint validation
- ✅ Request/response contracts
- ✅ Error handling
- ✅ Database operations
- ✅ Authentication flows
- ✅ CORS headers

**Running Tests:**
```bash
npm test              # Run all tests
npm run test:coverage # With coverage report
```

**Example Test:**
```typescript
it('should return 400 when no options selected', async () => {
  const request = new Request('http://localhost/api/generate-sentence', {
    method: 'POST',
    body: JSON.stringify({})
  });
  
  const response = await worker.fetch(request, mockEnv);
  
  expect(response.status).toBe(400);
  const data = await response.json();
  expect(data.success).toBe(false);
});
```

### Frontend Testing

**Test Types:**
1. **Unit Tests** - Component logic
2. **Snapshot Tests** - UI consistency
3. **Integration Tests** - Component interactions

**Tools:**
- Vitest - Test runner
- Testing Library - Component testing
- Storybook - Visual testing

**Running Tests:**
```bash
npm test              # Run tests
npm run test:ui       # Interactive UI
npm run storybook     # Component explorer
```

---

## Deployment & DevOps

### Deployment Architecture

```
GitHub Repository
  ↓ (push)
GitHub Actions CI/CD
  ↓
├─→ Frontend: Cloudflare Pages
└─→ Backend: Cloudflare Workers
```

### Backend Deployment

**Manual Deployment:**
```bash
npx wrangler deploy
```

**What Happens:**
1. TypeScript compiled to JavaScript
2. Code bundled
3. Uploaded to Cloudflare
4. Deployed to global edge network
5. Available at: sentence-generator-worker.jaun98last.workers.dev

**Environment Configuration:**
- Development: Local with `.dev.vars`
- Production: Cloudflare secrets

**Setting Production Secrets:**
```bash
npx wrangler secret put GOOGLE_CLIENT_ID
npx wrangler secret put GOOGLE_CLIENT_SECRET
npx wrangler secret put GITHUB_CLIENT_ID
npx wrangler secret put GITHUB_CLIENT_SECRET
npx wrangler secret put JWT_SECRET
```

### Frontend Deployment

**Automatic Deployment:**
- Push to GitHub → Cloudflare Pages auto-deploys

**Build Configuration:**
```json
{
  "build": {
    "command": "npm run build",
    "directory": "dist"
  }
}
```

**Environment Variables:**
- `VITE_API_BASE_URL` - Backend API URL

### Database Management

**Local Development:**
```bash
npm run db:migrate:local  # Apply migrations
npm run db:seed:local     # Seed data
```

**Production:**
```bash
npm run db:migrate        # Apply to production
```

**Database Location:**
- Local: `.wrangler/state/v3/d1/`
- Production: Cloudflare D1 (distributed globally)

---

## Common Manager Questions & Answers

### General Architecture

**Q: How does the frontend and backend communicate?**

A: The frontend (React app on Cloudflare Pages) makes HTTP requests to the backend (Cloudflare Worker). We use a Cloudflare Pages Function as a proxy that forwards `/api/*` requests to the Worker backend. This handles CORS and keeps the API URL consistent.

**Q: What is a Cloudflare Worker?**

A: It's a serverless JavaScript runtime that runs on Cloudflare's global edge network. Instead of managing servers, our code runs on-demand across 200+ data centers worldwide, providing low latency and high availability.

**Q: Why did you choose this tech stack?**

A: 
- **Cloudflare Workers**: Serverless, globally distributed, cost-effective
- **D1 Database**: Serverless SQLite, no database management needed
- **Cloudflare AI**: Built-in AI without managing GPUs
- **React**: Industry-standard, great developer experience
- **TypeScript**: Type safety reduces bugs

### Database & Migrations

**Q: What are database migrations?**

A: Migrations are version-controlled SQL files that define database schema changes. They allow us to:
- Track database evolution over time
- Apply changes consistently across environments
- Collaborate on schema changes
- Rollback if needed

Example: `0001_create_tables.sql` creates the initial Categories and Words tables.

**Q: How do you run migrations?**

A: 
- **Local**: `npm run db:migrate:local`
- **Production**: `npm run db:migrate`

Wrangler (Cloudflare's CLI) reads migration files in order and applies them to the D1 database.

**Q: Where is the database stored?**

A: 
- **Local**: SQLite file in `.wrangler/state/v3/d1/`
- **Production**: Cloudflare D1 (distributed globally, backed up automatically)

### Authentication

**Q: How did you set up authentication?**

A: We implemented three authentication methods:

1. **Email/Password**: 
   - Passwords hashed with bcrypt
   - Stored in Users table
   - JWT tokens for session management

2. **Google OAuth**:
   - Configured OAuth app in Google Cloud Console
   - Redirect flow: App → Google → Backend → App
   - Exchange authorization code for user info

3. **GitHub OAuth**:
   - Similar to Google
   - Configured in GitHub Developer Settings

All methods generate a JWT token that the frontend stores in localStorage and includes in API requests.

**Q: How do you secure API endpoints?**

A: Protected endpoints check for a valid JWT token in the Authorization header:
```
Authorization: Bearer <jwt-token>
```

The backend verifies the token, extracts the user ID, and ensures the user exists before processing the request.

**Q: Where are OAuth secrets stored?**

A:
- **Local**: `.dev.vars` file (gitignored)
- **Production**: Cloudflare secrets (encrypted, not in code)

We use `wrangler secret put` to set production secrets securely.

### AI Integration

**Q: How did you integrate AI?**

A: We use Cloudflare AI Workers AI platform:

1. **Configuration**: Added AI binding in `wrangler.toml`
2. **Model**: LLaMA 3.1 8B Instruct
3. **Usage**: Call `env.AI.run()` with model name and prompt
4. **Prompt Engineering**: Dynamically build prompts based on user selections

**Q: How does AI sentence generation work?**

A:
1. User selects word types and specific words
2. Backend constructs a prompt: "Generate a sentence with a noun and verb using 'cat' and 'jumps'"
3. Sends prompt to Cloudflare AI
4. AI returns generated sentence
5. Backend saves to history (if user logged in)
6. Returns sentence to frontend

**Q: What AI model are you using?**

A: **LLaMA 3.1 8B Instruct** - Meta's instruction-tuned language model, optimized for following prompts and generating coherent text.

### Frontend Architecture

**Q: What are React hooks?**

A: Hooks are functions that let you use React features in functional components:
- `useState` - Manage component state
- `useEffect` - Handle side effects (API calls, subscriptions)
- `useContext` - Access global state
- Custom hooks - Reusable logic (e.g., `useWords`)

**Q: What is the AuthContext?**

A: It's a React Context that provides authentication state and functions to the entire app:
- Current user
- Login/logout functions
- Token management
- OAuth redirects

This avoids passing auth props through every component ("prop drilling").

**Q: How do components fetch data?**

A: Through the API service layer (`src/services/api.ts`):
```typescript
const words = await api.getWordsByPartOfSpeech('noun');
```

The service handles:
- Constructing requests
- Adding authentication headers
- Parsing responses
- Error handling

### API & Handlers

**Q: What are handlers?**

A: Handlers are functions that process HTTP requests:
1. Parse request data
2. Validate input
3. Call service layer (business logic)
4. Format response
5. Handle errors

Example: Login handler validates credentials, calls AuthService, returns JWT.

**Q: Where are your APIs?**

A: All API endpoints are in `src/index.ts`:
- `/api/auth/*` - Authentication
- `/api/categories` - Word categories
- `/api/words` - Words by category
- `/api/generate-sentence` - AI generation
- `/api/history/*` - Sentence history

**Q: How do you handle CORS?**

A: We add CORS headers to all responses:
```typescript
const CORS_HEADERS = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Methods': 'GET, POST, DELETE, OPTIONS',
  'Access-Control-Allow-Headers': 'Content-Type, Authorization',
};
```

OPTIONS requests return immediately with these headers.

### Testing

**Q: What testing do you have?**

A:
- **Backend**: 77 tests covering API contracts, migrations, and business logic
- **Frontend**: Unit tests, snapshot tests, integration tests
- **Tools**: Vitest, Testing Library, Storybook

**Q: How do you run tests?**

A:
- Backend: `npm test` in `sentence-generator-worker/`
- Frontend: `npm test` in `sentence-generator/`
- Coverage: `npm run test:coverage`

**Q: What do the tests cover?**

A:
- API endpoint validation
- Request/response contracts
- Error handling
- Authentication flows
- Database operations
- Component rendering
- User interactions

### Deployment

**Q: How do you deploy?**

A:
- **Backend**: `npx wrangler deploy` (manual) or GitHub Actions (automatic)
- **Frontend**: Automatic on git push to GitHub (Cloudflare Pages)

**Q: What environments do you have?**

A:
- **Local Development**: localhost with local D1 database
- **Production**: Cloudflare global network

**Q: How long does deployment take?**

A:
- **Backend**: ~30 seconds (build + upload + deploy)
- **Frontend**: ~2 minutes (build + deploy + CDN propagation)

**Q: Can you rollback deployments?**

A: Yes, Cloudflare keeps deployment history. You can rollback through the dashboard or redeploy a previous version.

### Performance & Scalability

**Q: How does the app scale?**

A:
- **Workers**: Auto-scale globally, handle millions of requests
- **D1 Database**: Automatically replicated, no capacity planning needed
- **Cloudflare AI**: Serverless, scales with usage
- **Pages**: Static assets on global CDN

**Q: What's the latency?**

A:
- **API Requests**: <50ms (edge network proximity)
- **AI Generation**: ~1-2 seconds (model inference time)
- **Database Queries**: <10ms (local to worker)

**Q: What about costs?**

A:
- **Workers**: Free tier: 100k requests/day
- **D1**: Free tier: 5M reads, 100k writes/day
- **AI**: Pay per request (~$0.01 per 1000 requests)
- **Pages**: Free tier: Unlimited bandwidth

### Code Quality

**Q: How do you ensure code quality?**

A:
- **TypeScript**: Type safety catches errors at compile time
- **ESLint**: Code linting for consistency
- **Testing**: 77+ tests with good coverage
- **Code Reviews**: (if applicable)
- **Storybook**: Component documentation

**Q: What coding principles do you follow?**

A:
- **DRY** (Don't Repeat Yourself): Reusable functions and components
- **SOLID**: Single responsibility, dependency injection
- **Separation of Concerns**: Handlers, services, components
- **Type Safety**: TypeScript throughout

### Security

**Q: How do you handle security?**

A:
- **Password Hashing**: bcrypt with salt
- **JWT Tokens**: Signed, time-limited
- **HTTPS**: All traffic encrypted
- **Secrets Management**: Cloudflare secrets (not in code)
- **Input Validation**: All user input validated
- **SQL Injection**: Parameterized queries (D1 ORM)

**Q: Where are sensitive credentials stored?**

A:
- **Never in code or git**
- **Local**: `.dev.vars` (gitignored)
- **Production**: Cloudflare secrets (encrypted)

### Future Improvements

**Q: What would you add next?**

A:
- Rate limiting for API endpoints
- More AI models (different styles/tones)
- Sentence sharing (public URLs)
- User preferences/settings
- Advanced search in history
- Sentence editing/refinement
- Export history (PDF, CSV)

---

## Quick Reference Commands

### Backend (sentence-generator-worker/)

```bash
# Development
npm run dev                  # Start local dev server
npm run start               # Migrate, seed, and start dev

# Database
npm run db:migrate:local    # Apply migrations locally
npm run db:seed:local       # Seed local database
npm run db:setup            # Migrate + seed

# Testing
npm test                    # Run tests
npm run test:coverage       # With coverage

# Deployment
npx wrangler deploy         # Deploy to production
npx wrangler secret put X   # Set production secret
```

### Frontend (sentence-generator/)

```bash
# Development
npm run dev                 # Start dev server (localhost:3000)

# Building
npm run build              # Production build
npm run preview            # Preview production build

# Testing
npm test                   # Run tests
npm run test:ui            # Interactive test UI
npm run test:coverage      # With coverage

# Storybook
npm run storybook          # Component explorer
npm run build-storybook    # Build Storybook
```

---

## Demo Script Suggestion

### 1. Introduction (2 min)
- "I built a full-stack AI-powered sentence generator"
- Show live app: https://sentence-generator-react.pages.dev
- Tech stack: React, Cloudflare Workers, D1, AI

### 2. User Flow Demo (3 min)
- Sign up / Login (show OAuth options)
- Select word types
- Choose specific words from dropdown
- Generate AI sentence
- View in history
- Delete from history

### 3. Architecture Overview (3 min)
- Frontend: React on Cloudflare Pages
- Backend: Cloudflare Worker (serverless)
- Database: D1 (SQLite)
- AI: LLaMA 3.1 8B Instruct

### 4. Technical Deep Dive (5 min)
- Show code: API handler example
- Explain authentication flow
- Demonstrate AI prompt construction
- Show database migrations
- Run tests live

### 5. DevOps & Deployment (2 min)
- Show GitHub repo
- Explain CI/CD pipeline
- Demonstrate deployment
- Show Cloudflare dashboard

### 6. Q&A (5 min)
- Use this guide to answer questions

---

## Key Talking Points

✅ **Full-stack TypeScript** - Type safety from frontend to backend
✅ **Serverless Architecture** - No server management, global distribution
✅ **AI Integration** - Cloudflare AI with LLaMA 3.1
✅ **Multi-Auth** - Email, Google OAuth, GitHub OAuth
✅ **Comprehensive Testing** - 77 backend tests, frontend coverage
✅ **Production Ready** - Deployed and accessible globally
✅ **Clean Code** - DRY principles, service layer pattern, no comments
✅ **Security First** - JWT, bcrypt, secrets management
✅ **Database Migrations** - Version-controlled schema
✅ **Modern UI** - React 19, TailwindCSS, responsive design

---

*This guide covers everything you need to confidently demo and discuss your Sentence Generator application. Good luck with your presentation!*
