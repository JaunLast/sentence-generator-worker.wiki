# Setup Instructions for SonarCloud & Chromatic

Follow these steps to complete the integration setup.

---

## 🔐 Step 1: Get Your SonarCloud Token

1. Go to [SonarCloud](https://sonarcloud.io)
2. Click your profile icon (top right) → **My Account**
3. Go to **Security** tab
4. Under **Generate Tokens**:
   - Name: `GitHub Actions`
   - Type: `Global Analysis Token` or `Project Analysis Token`
   - Click **Generate**
5. **Copy the token** (you won't see it again!)

---

## 🔐 Step 2: Add SONAR_TOKEN to GitHub

1. Go to your GitHub repository: `https://github.com/JaunLast/sentence-generator`
2. Click **Settings** (top menu)
3. In left sidebar: **Secrets and variables** → **Actions**
4. Click **New repository secret**
5. Fill in:
   - **Name**: `SONAR_TOKEN`
   - **Secret**: Paste the token from Step 1
6. Click **Add secret**

---

## 🎨 Step 3: Set Up Chromatic

### 3a. Create Chromatic Account

1. Go to [chromatic.com](https://www.chromatic.com)
2. Click **Sign up** → Sign in with GitHub
3. Authorize Chromatic to access your GitHub

### 3b. Create Chromatic Project

1. Click **Add project**
2. Select your repository: `sentence-generator`
3. Click **Create project**
4. **Copy your Project Token** (shown on screen)
5. **Copy your Project ID** (in the URL or project settings)

### 3c. Update Chromatic Config

Open `chromatic.config.json` and update:

```json
{
  "projectId": "YOUR_PROJECT_ID_HERE"
}
```

Replace `YOUR_PROJECT_ID_HERE` with the actual project ID from Chromatic.

---

## 🔐 Step 4: Add CHROMATIC_PROJECT_TOKEN to GitHub

1. Go to your GitHub repository settings (same as Step 2)
2. **Secrets and variables** → **Actions**
3. Click **New repository secret**
4. Fill in:
   - **Name**: `CHROMATIC_PROJECT_TOKEN`
   - **Secret**: Paste the token from Step 3b
5. Click **Add secret**

---

## ✅ Step 5: Verify Setup

### Check GitHub Secrets

You should now have 2 secrets in GitHub:
- ✅ `SONAR_TOKEN`
- ✅ `CHROMATIC_PROJECT_TOKEN`

### Check Files Created

You should have these files:
- ✅ `.github/workflows/sonarcloud.yml`
- ✅ `.github/workflows/chromatic.yml`
- ✅ `.sonarcloud.properties`
- ✅ `chromatic.config.json`

---

## 🚀 Step 6: Test Locally (Optional)

### Test Chromatic Locally

```bash
# Set your token temporarily (Windows PowerShell)
$env:CHROMATIC_PROJECT_TOKEN="your-token-here"

# Run Chromatic
npm run chromatic
```

### Test Coverage for SonarCloud

```bash
# Generate coverage report
npm run test:coverage

# Check that coverage/lcov.info was created
```

---

## 🎯 Step 7: Push to GitHub

1. Commit all changes:
   ```bash
   git add .
   git commit -m "Add SonarCloud and Chromatic CI/CD integration"
   git push
   ```

2. Go to your GitHub repository → **Actions** tab

3. You should see two workflows running:
   - ✅ **SonarCloud Analysis**
   - ✅ **Chromatic Visual Testing**

---

## 📊 View Results

### SonarCloud Results

1. Go to [sonarcloud.io](https://sonarcloud.io)
2. Select your project
3. View code quality metrics, coverage, and issues

### Chromatic Results

1. Go to [chromatic.com](https://www.chromatic.com)
2. Select your project
3. View visual snapshots and changes

---

## 🔧 Troubleshooting

### SonarCloud Workflow Fails

**Error: "SONAR_TOKEN not found"**
- Check that you added the secret correctly in GitHub
- Secret name must be exactly `SONAR_TOKEN`

**Error: "Coverage file not found"**
- Run `npm run test:coverage` locally to verify it works
- Check that `coverage/lcov.info` is generated

### Chromatic Workflow Fails

**Error: "CHROMATIC_PROJECT_TOKEN not found"**
- Check that you added the secret correctly in GitHub
- Secret name must be exactly `CHROMATIC_PROJECT_TOKEN`

**Error: "Storybook build failed"**
- Run `npm run build-storybook` locally to verify it works
- Check for any Storybook configuration issues

### Workflows Don't Trigger

- Make sure you pushed to `main` or `master` branch
- Check `.github/workflows/` files are in the repository
- Go to **Actions** tab → Enable workflows if disabled

---

## 📝 Summary

After completing these steps, you'll have:

✅ **Automated Code Quality Checks** (SonarCloud)
- Runs on every push and PR
- Analyzes code quality, bugs, vulnerabilities
- Tracks test coverage

✅ **Automated Visual Regression Testing** (Chromatic)
- Runs on every push and PR
- Captures component snapshots
- Detects visual changes

Both will appear as checks on your pull requests! 🎉

---

## 🆘 Need Help?

- SonarCloud Docs: https://docs.sonarcloud.io/
- Chromatic Docs: https://www.chromatic.com/docs/
- GitHub Actions Docs: https://docs.github.com/en/actions

---

**You're all set! Happy coding! 🚀**
