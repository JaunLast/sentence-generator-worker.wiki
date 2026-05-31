# SonarCloud & Chromatic Setup Guide

This guide explains how to configure SonarCloud for code quality analysis and Chromatic for visual regression testing.

---

## 🔍 SonarCloud Configuration

SonarCloud provides automated code quality and security analysis for your project.

### Prerequisites

1. **SonarCloud Account**: Sign up at [sonarcloud.io](https://sonarcloud.io)
2. **GitHub Integration**: Connect your GitHub repository to SonarCloud

### Setup Steps

#### 1. Import Your Project

1. Go to [SonarCloud](https://sonarcloud.io)
2. Click **"+"** → **"Analyze new project"**
3. Select your GitHub repository
4. Choose **"With GitHub Actions"** for CI/CD integration

#### 2. Update Configuration File

Edit `.sonarcloud.properties` with your project details:

```properties
sonar.projectKey=YOUR_GITHUB_ORG_sentence-generator-frontend
sonar.organization=YOUR_SONARCLOUD_ORG
```

**Find your values:**
- `projectKey`: Shown in SonarCloud project settings
- `organization`: Your SonarCloud organization key

#### 3. Add GitHub Actions Workflow

Create `.github/workflows/sonarcloud.yml`:

```yaml
name: SonarCloud Analysis

on:
  push:
    branches:
      - main
      - develop
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  sonarcloud:
    name: SonarCloud
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Shallow clones should be disabled for better analysis

      - name: Install dependencies
        run: npm ci

      - name: Run tests with coverage
        run: npm run test:coverage

      - name: SonarCloud Scan
        uses: SonarSource/sonarcloud-github-action@master
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

#### 4. Add SonarCloud Token

1. In SonarCloud, go to **My Account** → **Security** → **Generate Token**
2. Copy the token
3. In GitHub: **Settings** → **Secrets and variables** → **Actions** → **New repository secret**
4. Name: `SONAR_TOKEN`
5. Value: Paste your token

### What Gets Analyzed

✅ **Code Quality**
- Code smells
- Bugs
- Vulnerabilities
- Security hotspots
- Technical debt

✅ **Test Coverage**
- Line coverage
- Branch coverage
- Uncovered lines

✅ **Code Duplication**
- Duplicated blocks
- Duplicated lines

### Exclusions

The following are excluded from analysis:
- `node_modules/`
- `dist/`, `build/`, `coverage/`
- Storybook files (`*.stories.tsx`)
- Config files (`vite.config.ts`, etc.)
- Test files (included in coverage but not quality metrics)

### View Results

1. Go to [sonarcloud.io](https://sonarcloud.io)
2. Select your project
3. View metrics, issues, and coverage reports

---

## 🎨 Chromatic Configuration

Chromatic provides visual regression testing for your Storybook components.

### Prerequisites

1. **Chromatic Account**: Sign up at [chromatic.com](https://www.chromatic.com)
2. **Storybook**: Already configured in this project

### Setup Steps

#### 1. Create Chromatic Project

1. Go to [chromatic.com](https://www.chromatic.com)
2. Click **"Add project"**
3. Select your GitHub repository
4. Copy your **Project Token**

#### 2. Add Chromatic Token

**Option A: Environment Variable (Local)**
```bash
export CHROMATIC_PROJECT_TOKEN=your_token_here
```

**Option B: GitHub Secret (CI/CD)**
1. GitHub: **Settings** → **Secrets and variables** → **Actions**
2. **New repository secret**
3. Name: `CHROMATIC_PROJECT_TOKEN`
4. Value: Paste your token

#### 3. Update Configuration

Edit `chromatic.config.json`:

```json
{
  "projectId": "YOUR_CHROMATIC_PROJECT_ID"
}
```

Find your project ID in Chromatic project settings.

#### 4. Run Chromatic

**Local Testing:**
```bash
npm run chromatic
```

**First Run:**
```bash
npx chromatic --project-token=YOUR_TOKEN
```

This will:
- Build your Storybook
- Upload snapshots to Chromatic
- Create a baseline for visual regression testing

### GitHub Actions Integration

Create `.github/workflows/chromatic.yml`:

```yaml
name: Chromatic

on:
  push:
    branches:
      - main
  pull_request:

jobs:
  chromatic:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Required for Chromatic

      - name: Install dependencies
        run: npm ci

      - name: Run Chromatic
        uses: chromaui/action@latest
        with:
          projectToken: ${{ secrets.CHROMATIC_PROJECT_TOKEN }}
          exitZeroOnChanges: true
```

### How It Works

1. **Build Storybook**: Chromatic builds your stories
2. **Capture Snapshots**: Takes screenshots of each component
3. **Compare Changes**: Compares with baseline snapshots
4. **Review UI Changes**: Highlights visual differences
5. **Accept/Reject**: Approve changes or fix issues

### Chromatic Features

✅ **Visual Regression Testing**
- Pixel-perfect comparison
- Cross-browser testing
- Responsive viewport testing

✅ **UI Review**
- Side-by-side comparisons
- Diff highlighting
- Comment on changes

✅ **Collaboration**
- Share builds with team
- Approve/reject changes
- Track UI history

### Configuration Options

Edit `chromatic.config.json` for advanced settings:

```json
{
  "projectId": "YOUR_PROJECT_ID",
  "buildScriptName": "build-storybook",
  "storybookBuildDir": "storybook-static",
  "exitZeroOnChanges": true,
  "exitOnceUploaded": true,
  "autoAcceptChanges": false,
  "skip": false,
  "externals": ["public/**"],
  "ignoreLastBuildOnBranch": "main"
}
```

**Options:**
- `exitZeroOnChanges`: Don't fail CI on visual changes
- `autoAcceptChanges`: Auto-approve changes on specific branches
- `skip`: Skip Chromatic run (useful for draft PRs)
- `externals`: Files to include in snapshot context

### View Results

1. Go to [chromatic.com](https://www.chromatic.com)
2. Select your project
3. View builds, snapshots, and changes
4. Review and accept/reject UI changes

---

## 🚀 Quick Start Commands

### SonarCloud
```bash
# Run tests with coverage (required for SonarCloud)
npm run test:coverage

# SonarCloud will run automatically on push via GitHub Actions
```

### Chromatic
```bash
# Run Chromatic visual regression tests
npm run chromatic

# First time setup
npx chromatic --project-token=YOUR_TOKEN
```

---

## 📊 CI/CD Integration

Both tools integrate seamlessly with GitHub Actions:

### On Pull Request:
1. **SonarCloud** analyzes code quality and coverage
2. **Chromatic** checks for visual regressions
3. Results appear as PR checks
4. Review and approve before merging

### On Push to Main:
1. **SonarCloud** updates quality metrics
2. **Chromatic** creates new baseline snapshots
3. Dashboards show project health

---

## 🔧 Troubleshooting

### SonarCloud Issues

**Coverage not showing:**
- Ensure `npm run test:coverage` generates `coverage/lcov.info`
- Check `.sonarcloud.properties` has correct coverage path
- Verify tests are running in CI

**Analysis failing:**
- Check `SONAR_TOKEN` is set in GitHub secrets
- Verify `sonar.projectKey` and `sonar.organization` are correct
- Review SonarCloud logs in GitHub Actions

### Chromatic Issues

**Build failing:**
- Ensure Storybook builds locally: `npm run build-storybook`
- Check `CHROMATIC_PROJECT_TOKEN` is set
- Verify `chromatic.config.json` has correct `projectId`

**Too many snapshots:**
- Review which stories are being captured
- Use `chromatic-ignore` to skip specific stories
- Consider snapshot limits on your Chromatic plan

**Visual changes not detected:**
- Ensure baseline exists (run Chromatic on main branch first)
- Check viewport settings match
- Review Chromatic threshold settings

---

## 📚 Additional Resources

### SonarCloud
- [Documentation](https://docs.sonarcloud.io/)
- [Quality Gates](https://docs.sonarcloud.io/improving/quality-gates/)
- [GitHub Integration](https://docs.sonarcloud.io/advanced-setup/ci-based-analysis/github-actions/)

### Chromatic
- [Documentation](https://www.chromatic.com/docs/)
- [Storybook Integration](https://www.chromatic.com/docs/storybook)
- [CI/CD Setup](https://www.chromatic.com/docs/ci)

---

## ✅ Success Criteria

### SonarCloud
- ✅ Code coverage > 80%
- ✅ No critical bugs or vulnerabilities
- ✅ Quality gate passing
- ✅ Technical debt < 5%

### Chromatic
- ✅ All UI changes reviewed
- ✅ No unintended visual regressions
- ✅ Baseline snapshots up to date
- ✅ Cross-browser compatibility verified

---

**Happy Testing! 🎉**
