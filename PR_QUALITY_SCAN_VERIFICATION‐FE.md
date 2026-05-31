# PR Quality Scan Verification Guide

This guide will help you verify that Pull Requests trigger SonarCloud and Chromatic quality scans.

---

## ✅ Prerequisites

Before testing, ensure you have:

1. **GitHub Secrets Added**:
   - `SONAR_TOKEN` (from SonarCloud)
   - `CHROMATIC_PROJECT_TOKEN` (from Chromatic)

2. **Configuration Files Updated**:
   - `.sonarcloud.properties` with your project key and organization
   - `chromatic.config.json` with your project ID

3. **Workflows Committed**:
   - `.github/workflows/sonarcloud.yml`
   - `.github/workflows/chromatic.yml`

---

## 🧪 Verification Steps

### Step 1: Check GitHub Secrets

1. Go to your GitHub repository
2. Navigate to **Settings** → **Secrets and variables** → **Actions**
3. Verify you have both secrets:
   - ✅ `SONAR_TOKEN`
   - ✅ `CHROMATIC_PROJECT_TOKEN`

### Step 2: Commit and Push Workflows

If you haven't already pushed the workflows:

```bash
cd C:\sentence-generator
git add .
git commit -m "Add SonarCloud and Chromatic CI/CD workflows"
git push origin master
```

### Step 3: Create a Test Branch

```bash
# Create a new branch for testing
git checkout -b test/quality-scans

# Make a small change (e.g., update README)
echo "Testing quality scans" >> README.md

# Commit the change
git add README.md
git commit -m "Test: Verify quality scans trigger on PR"

# Push the branch
git push origin test/quality-scans
```

### Step 4: Create a Pull Request

1. Go to your GitHub repository
2. Click **"Pull requests"** tab
3. Click **"New pull request"**
4. Select:
   - Base: `master` (or `main`)
   - Compare: `test/quality-scans`
5. Click **"Create pull request"**
6. Add title: "Test: Verify Quality Scans"
7. Click **"Create pull request"**

### Step 5: Verify Workflows Trigger

After creating the PR, you should see:

1. **GitHub Actions Tab**:
   - Go to **Actions** tab in your repository
   - You should see two workflows running:
     - ✅ **SonarCloud Analysis**
     - ✅ **Chromatic Visual Testing**

2. **PR Checks**:
   - Go back to your Pull Request
   - Scroll down to see the checks section
   - You should see:
     - ⏳ **SonarCloud** (running or completed)
     - ⏳ **Chromatic** (running or completed)

### Step 6: Review Results

#### SonarCloud Results

1. Wait for SonarCloud workflow to complete
2. Click on the **SonarCloud** check in your PR
3. Click **"Details"** to view the analysis
4. You should see:
   - Code quality metrics
   - Test coverage
   - Any issues found
   - Quality gate status (Pass/Fail)

#### Chromatic Results

1. Wait for Chromatic workflow to complete
2. Click on the **Chromatic** check in your PR
3. Click **"Details"** to view the build
4. You should see:
   - Component snapshots
   - Visual changes (if any)
   - Comparison with baseline

---

## 🎯 Expected Behavior

### On Pull Request Creation:

✅ **SonarCloud Workflow** should:
- Run automatically
- Analyze code quality
- Check test coverage
- Report results as a PR check
- Show quality gate status

✅ **Chromatic Workflow** should:
- Run automatically
- Build Storybook
- Capture component snapshots
- Compare with baseline
- Report visual changes as a PR check

### On Pull Request Update:

✅ Both workflows should:
- Re-run automatically when you push new commits
- Update the check status
- Show new results

---

## 🔍 Troubleshooting

### Workflows Don't Trigger

**Check 1: Workflow Files Exist**
```bash
ls .github/workflows/
# Should show: sonarcloud.yml, chromatic.yml
```

**Check 2: Workflows Are Committed**
```bash
git log --oneline --all -- .github/workflows/
# Should show commit with workflow files
```

**Check 3: GitHub Actions Enabled**
- Go to **Settings** → **Actions** → **General**
- Ensure "Allow all actions and reusable workflows" is selected

### SonarCloud Fails

**Error: "SONAR_TOKEN not found"**
- Verify secret name is exactly `SONAR_TOKEN`
- Check secret is added to repository (not organization)

**Error: "Quality gate failed"**
- This is expected if code quality is below threshold
- Review SonarCloud report for issues
- Fix issues and push again

**Error: "Coverage file not found"**
- Ensure tests run successfully: `npm run test:coverage`
- Check `coverage/lcov.info` is generated
- Verify `.sonarcloud.properties` has correct coverage path

### Chromatic Fails

**Error: "CHROMATIC_PROJECT_TOKEN not found"**
- Verify secret name is exactly `CHROMATIC_PROJECT_TOKEN`
- Check secret is added to repository

**Error: "Storybook build failed"**
- Test locally: `npm run build-storybook`
- Check for Storybook configuration errors
- Ensure all dependencies are installed

**Error: "No stories found"**
- Verify you have `.stories.tsx` files in `src/`
- Check Storybook configuration in `.storybook/`

---

## ✅ Verification Checklist

Use this checklist to confirm everything is working:

### Before Creating PR:
- [ ] GitHub secrets added (SONAR_TOKEN, CHROMATIC_PROJECT_TOKEN)
- [ ] Configuration files updated (.sonarcloud.properties, chromatic.config.json)
- [ ] Workflow files committed and pushed
- [ ] Tests pass locally (`npm run test`)
- [ ] Storybook builds locally (`npm run build-storybook`)

### After Creating PR:
- [ ] SonarCloud workflow appears in Actions tab
- [ ] Chromatic workflow appears in Actions tab
- [ ] Both workflows show as checks on PR
- [ ] SonarCloud analysis completes successfully
- [ ] Chromatic build completes successfully
- [ ] Results are visible in PR checks

### On PR Update:
- [ ] Workflows re-run automatically on new commits
- [ ] Updated results appear in PR checks
- [ ] Can view detailed reports by clicking "Details"

---

## 📊 Success Criteria

Your PR quality scans are working correctly if:

✅ **Automatic Triggering**
- Workflows run automatically on PR creation
- Workflows re-run on PR updates
- No manual intervention needed

✅ **SonarCloud Integration**
- Code quality analysis completes
- Coverage report generated
- Quality gate status shown
- Issues reported in PR

✅ **Chromatic Integration**
- Storybook builds successfully
- Snapshots captured
- Visual changes detected
- Review link available

✅ **PR Checks**
- Both checks appear on PR
- Status updates in real-time
- Can click "Details" to view reports
- Checks block merge if configured

---

## 🎉 Next Steps

Once verification is complete:

1. **Merge the Test PR** (if all checks pass)
2. **Delete the test branch**
3. **Configure branch protection rules** (optional):
   - Require SonarCloud check to pass
   - Require Chromatic check to pass
   - Prevent merging if quality gate fails

4. **Set up notifications** (optional):
   - SonarCloud email notifications
   - Chromatic Slack/Discord integration
   - GitHub Actions notifications

---

## 📚 Additional Resources

- **SonarCloud**: [docs.sonarcloud.io](https://docs.sonarcloud.io/)
- **Chromatic**: [chromatic.com/docs](https://www.chromatic.com/docs/)
- **GitHub Actions**: [docs.github.com/actions](https://docs.github.com/en/actions)

---

**Happy Testing! 🚀**
