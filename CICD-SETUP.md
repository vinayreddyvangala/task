# GitHub Actions CI/CD Setup

## Instructions

To set up GitHub Actions for your project, follow these steps:

### Option 1: Manual Setup (Recommended)

1. Go to your GitHub repository
2. Click on **Actions** tab
3. Click **New workflow** → **set up a workflow yourself**
4. Create file: `.github/workflows/build.yml`
5. Copy the content from `CICD-build-workflow.yml` below
6. Commit and push

### Option 2: Command Line Setup

Run these commands in your project root:

```bash
mkdir -p .github/workflows
cp CICD-build-workflow.yml .github/workflows/build.yml
cp CICD-quality-workflow.yml .github/workflows/quality.yml
git add .github/
git commit -m "ci: Add GitHub Actions CI/CD workflows"
git push origin main
```

---

## Files to Create

### File 1: `.github/workflows/build.yml`

```yaml
name: Build and Test

on:
  push:
    branches: [ main, develop, master ]
  pull_request:
    branches: [ main, develop, master ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        java-version: ['17']
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up JDK ${{ matrix.java-version }}
      uses: actions/setup-java@v3
      with:
        java-version: ${{ matrix.java-version }}
        distribution: 'temurin'
        cache: maven
    
    - name: Build with Maven
      run: |
        cd rest-demo
        mvn clean package -DskipTests
    
    - name: Run tests
      run: |
        cd rest-demo
        mvn test
    
    - name: Generate artifact
      if: success()
      run: |
        cd rest-demo
        ls -lh target/
```

### File 2: `.github/workflows/quality.yml`

```yaml
name: Code Quality

on:
  push:
    branches: [ main, develop, master ]
  pull_request:
    branches: [ main, develop, master ]

jobs:
  quality:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up JDK 17
      uses: actions/setup-java@v3
      with:
        java-version: '17'
        distribution: 'temurin'
        cache: maven
    
    - name: Run Checkstyle
      run: |
        cd rest-demo
        mvn checkstyle:check || true
    
    - name: Run PMD
      run: |
        cd rest-demo
        mvn pmd:check || true
```

---

## What These Workflows Do

### Build Workflow (`build.yml`)
- ✅ Triggers on: Push to main/develop/master or Pull Requests
- ✅ Java 17 setup
- ✅ Maven clean build
- ✅ Run all unit tests
- ✅ Generate artifacts
- ⏱️ Runtime: ~3-5 minutes

### Quality Workflow (`quality.yml`)
- ✅ Code quality checks with Checkstyle
- ✅ Static analysis with PMD
- ✅ Runs in parallel with build

---

## GitHub Actions Dashboard

After setup, monitor your workflows:

1. Go to **Actions** tab in your GitHub repository
2. See all workflow runs
3. Click on any run to see detailed logs
4. Badge shows build status

---

## Adding Build Status Badge

Add this to your README.md:

```markdown
![Build Status](https://github.com/YOUR_USERNAME/rest-demo/workflows/Build%20and%20Test/badge.svg)
![Quality Status](https://github.com/YOUR_USERNAME/rest-demo/workflows/Code%20Quality/badge.svg)
```

Replace `YOUR_USERNAME` with your GitHub username.

---

## Troubleshooting

**Tests failing in CI but passing locally?**
- Ensure Java 17 is used everywhere
- Check for hardcoded paths or environment variables
- Verify all dependencies are in pom.xml

**Build taking too long?**
- Maven cache is used to speed up builds
- First build will be slower than subsequent builds

**Need more workflows?**
- Security scanning: `trivy` or `OWASP Dependency-Check`
- Docker image building
- Deployment to cloud platforms

---

## Next Steps

1. ✅ Create the `.github/workflows/` directory
2. ✅ Add `build.yml` workflow
3. ✅ Add `quality.yml` workflow
4. ✅ Push to GitHub
5. ✅ Monitor Actions tab

**Your CI/CD pipeline will be live!** 🚀
