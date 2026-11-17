# GitHub Actions CI Optimization - Implementation Plan

## Executive Summary

**Current Performance**: 30-minute timeout, sequential browser testing, no caching
**Target Performance**: <10 minutes for full test suite, <3 minutes for PR smoke tests
**Expected Savings**: 60-80% reduction in CI time

---

## Phase 1: Quick Wins (Day 1-2)

### Objective
Implement caching and increase worker count to achieve 40-50% time reduction with minimal risk.

### Prerequisites
- None - these are foundational improvements
- Existing workflows are functional

### Changes

#### 1.1 Update Playwright Configuration (`website/tests/playwright.config.ts`)

**Change workers from 1 to 2** and enable blob reporter for future sharding:

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  timeout: 30 * 1000,

  // CHANGED: Increase workers in CI from 1 to 2 (GitHub runners have 2 cores)
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 2 : undefined, // CHANGED: Was 1

  // CHANGED: Add blob reporter for future sharding support
  reporter: process.env.CI ? [
    ['blob', { outputDir: 'blob-report' }],
    ['list'],
  ] : [
    ['html', { outputFolder: 'playwright-report', open: 'never' }],
    ['json', { outputFile: 'test-results/results.json' }],
    ['list'],
  ],

  use: {
    baseURL: process.env.PLAYWRIGHT_BASE_URL || 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    viewport: { width: 1280, height: 720 },
    navigationTimeout: 10 * 1000,
    actionTimeout: 5 * 1000,
  },

  projects: [
    {
      name: 'chromium',
      use: {
        ...devices['Desktop Chrome'],
        headless: true,
      },
    },
    {
      name: 'firefox',
      use: {
        ...devices['Desktop Firefox'],
        headless: true,
      },
    },
    {
      name: 'webkit',
      use: {
        ...devices['Desktop Safari'],
        headless: true,
      },
    },
    {
      name: 'Mobile Chrome',
      use: {
        ...devices['Pixel 5'],
        headless: true,
      },
    },
    {
      name: 'Mobile Safari',
      use: {
        ...devices['iPhone 12'],
        headless: true,
      },
    },
    {
      name: 'iPad',
      use: {
        ...devices['iPad Pro'],
        headless: true,
      },
    },
    {
      name: 'Desktop 1920x1080',
      use: {
        ...devices['Desktop Chrome'],
        viewport: { width: 1920, height: 1080 },
        headless: true,
      },
    },
    {
      name: 'Desktop 1366x768',
      use: {
        ...devices['Desktop Chrome'],
        viewport: { width: 1366, height: 768 },
        headless: true,
      },
    },
  ],

  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: true,
    timeout: 120 * 1000,
    stdout: 'ignore',
    stderr: 'pipe',
    cwd: '../src',
  },

  outputDir: 'test-results',

  expect: {
    timeout: 5 * 1000,
    toHaveScreenshot: {
      maxDiffPixels: 100,
    },
  },
});
```

#### 1.2 Update Playwright Workflow (`.github/workflows/playwright-tests.yml`)

**Add npm caching, Playwright browser caching, and install only needed browsers:**

```yaml
name: Playwright E2E Tests

on:
  push:
    branches: [main, dev, feature/*, fix/*]
  pull_request:
    branches: [main, dev]
  workflow_dispatch:

jobs:
  test:
    name: Playwright Tests
    runs-on: ubuntu-latest
    timeout-minutes: 30

    defaults:
      run:
        working-directory: website/src

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          # CHANGED: Use actions/setup-node caching for npm
          cache: 'npm'
          cache-dependency-path: |
            website/package-lock.json
            website/src/package-lock.json

      # NEW: Cache Playwright browsers (40-90 seconds savings)
      - name: Get Playwright version
        id: playwright-version
        run: echo "version=$(npm list @playwright/test --depth=0 --json | jq -r '.dependencies["@playwright/test"].version')" >> $GITHUB_OUTPUT
        working-directory: website

      - name: Cache Playwright browsers
        uses: actions/cache@v4
        id: playwright-cache
        with:
          path: ~/.cache/ms-playwright
          key: playwright-${{ runner.os }}-${{ steps.playwright-version.outputs.version }}

      - name: Install test dependencies
        run: npm ci
        working-directory: website

      - name: Install app dependencies
        run: npm ci

      # CHANGED: Only install browsers if cache missed
      - name: Install Playwright browsers
        if: steps.playwright-cache.outputs.cache-hit != 'true'
        run: npx playwright install --with-deps chromium firefox webkit
        working-directory: website

      # NEW: Install browser dependencies only (much faster when browsers cached)
      - name: Install browser dependencies
        if: steps.playwright-cache.outputs.cache-hit == 'true'
        run: npx playwright install-deps chromium firefox webkit
        working-directory: website

      - name: Build application
        run: npm run build

      - name: Run Playwright tests
        run: npx playwright test --config=tests/playwright.config.ts
        working-directory: website
        env:
          CI: true
          PLAYWRIGHT_BASE_URL: http://localhost:3000

      - name: Upload test results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report
          path: website/tests/blob-report/
          retention-days: 30

      - name: Upload test artifacts
        uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: test-results
          path: website/tests/test-results/
          retention-days: 7

  # Quick smoke test for PRs (subset of tests)
  smoke-test:
    name: Smoke Tests (Quick)
    runs-on: ubuntu-latest
    timeout-minutes: 10
    if: github.event_name == 'pull_request'

    defaults:
      run:
        working-directory: website/src

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: |
            website/package-lock.json
            website/src/package-lock.json

      # NEW: Cache Playwright browsers for smoke tests too
      - name: Get Playwright version
        id: playwright-version
        run: echo "version=$(npm list @playwright/test --depth=0 --json | jq -r '.dependencies["@playwright/test"].version')" >> $GITHUB_OUTPUT
        working-directory: website

      - name: Cache Playwright browsers
        uses: actions/cache@v4
        id: playwright-cache
        with:
          path: ~/.cache/ms-playwright
          key: playwright-${{ runner.os }}-${{ steps.playwright-version.outputs.version }}

      - name: Install test dependencies
        run: npm ci
        working-directory: website

      - name: Install app dependencies
        run: npm ci

      # CHANGED: Only install chromium for smoke tests, only if cache missed
      - name: Install Playwright Chromium
        if: steps.playwright-cache.outputs.cache-hit != 'true'
        run: npx playwright install --with-deps chromium
        working-directory: website

      - name: Install browser dependencies
        if: steps.playwright-cache.outputs.cache-hit == 'true'
        run: npx playwright install-deps chromium
        working-directory: website

      - name: Build application
        run: npm run build

      - name: Run smoke tests (Chromium only)
        run: npx playwright test --config=tests/playwright.config.ts --project=chromium navigation.spec.ts home-sections.spec.ts
        working-directory: website
        env:
          CI: true
          PLAYWRIGHT_BASE_URL: http://localhost:3000

      - name: Upload smoke test results
        uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: smoke-test-results
          path: website/tests/test-results/
          retention-days: 7
```

#### 1.3 Update Build Deploy Workflow (`.github/workflows/build-deploy.yml`)

**Replace `npm install` with `npm ci` and add npm caching:**

```yaml
name: Build and Deploy to GitHub Pages

on:
  push:
    branches:
      - main
      - dev

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: website/src

    steps:
      - name: Checkout main branch
        uses: actions/checkout@v4
        with:
          ref: main

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          # NEW: Add npm caching (50 seconds savings)
          cache: 'npm'
          cache-dependency-path: website/src/package-lock.json

      # CHANGED: Use npm ci instead of npm install (faster, more reliable)
      - name: Install dependencies
        run: npm ci

      - name: Build main branch
        run: npm run build -- --base=/blueprint/

      - name: Create deploy directory
        run: mkdir -p ../../deploy

      - name: Copy main build to root
        run: cp -r dist/* ../../deploy/

      - name: Checkout dev branch
        uses: actions/checkout@v4
        with:
          ref: dev
          clean: false

      - name: Clean previous build
        run: rm -rf dist node_modules

      # CHANGED: Use npm ci instead of npm install
      - name: Install dependencies for dev
        run: npm ci

      - name: Build dev branch
        run: npm run build -- --base=/blueprint/dev/

      - name: Copy dev build to /dev subdirectory
        run: |
          mkdir -p ../../deploy/dev
          cp -r dist/* ../../deploy/dev/

      - name: Upload combined artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: deploy

  deploy:
    needs: build-and-deploy
    runs-on: ubuntu-latest

    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

### Testing Strategy

#### Validation Steps
1. **Create feature branch and worktree**:
   ```bash
   cd repos/blueprint
   git checkout -b enhancement/phase1-caching
   git worktree add ../phase1-caching enhancement/phase1-caching
   cd ../phase1-caching
   ```

2. **Make changes** (apply all three file changes above)

3. **Commit and push**:
   ```bash
   git add .github/workflows/playwright-tests.yml
   git add .github/workflows/build-deploy.yml
   git add website/tests/playwright.config.ts
   git commit -m "Phase 1: Add caching and increase workers to 2

- Add npm dependency caching (~50s savings)
- Add Playwright browser caching (~40-90s savings)
- Increase CI workers from 1 to 2 (utilize 2 cores)
- Install only needed browsers per job
- Switch build workflow to npm ci
- Add blob reporter for future sharding"
   git push -u origin enhancement/phase1-caching
   ```

4. **Create PR and monitor**:
   - Open PR to dev or main
   - Watch both workflows run
   - Check timing in Actions tab
   - Verify cache hits on second run

#### Expected Behavior
- **First run**: Normal time (building caches)
- **Second run**:
  - npm install: ~50 seconds faster
  - Browser install: ~40-90 seconds faster
  - Test execution: ~20-30% faster (2 workers instead of 1)
- **Total savings**: 2-4 minutes per run

#### Success Criteria
- [ ] npm cache shows "Cache restored" in logs
- [ ] Playwright cache shows "Cache restored" in logs
- [ ] Test execution uses 2 workers (check logs)
- [ ] All tests pass
- [ ] Second run is significantly faster than first

### Rollback Plan

If issues arise:

```bash
cd ../phase1-caching
git revert HEAD
git push
```

Or revert individual files:
```bash
git checkout HEAD~1 .github/workflows/playwright-tests.yml
git checkout HEAD~1 .github/workflows/build-deploy.yml
git checkout HEAD~1 website/tests/playwright.config.ts
git add -A
git commit -m "Rollback Phase 1 changes"
git push
```

### Expected Impact

| Optimization | Time Saved | Confidence |
|--------------|------------|------------|
| npm caching | ~50s | High |
| Browser caching | ~40-90s | High |
| Workers 1→2 | ~20-30% test time | High |
| npm install→ci | ~10-20s | High |
| **Total Phase 1** | **~2-4 minutes** | **High** |

**Risk Level**: ⬇️ Low - Caching is standard practice, 2 workers is conservative

---

## Phase 2: Parallelization (Day 3-5)

### Objective
Implement 4-way test sharding and browser matrix parallelization to achieve 60-80% total time reduction.

### Prerequisites
- Phase 1 complete and stable
- Blob reporter working (from Phase 1)
- Browser caching stable

### Changes

#### 2.1 Create New Workflow (`.github/workflows/playwright-parallel.yml`)

**New matrix-based parallel workflow:**

```yaml
name: Playwright E2E Tests (Parallel)

on:
  push:
    branches: [main, dev, feature/*, fix/*]
  pull_request:
    branches: [main, dev]
  workflow_dispatch:

jobs:
  # Test matrix: 4 shards × 3 browsers = 12 parallel jobs
  test:
    name: Test (${{ matrix.browser }}, shard ${{ matrix.shard }})
    runs-on: ubuntu-latest
    timeout-minutes: 15  # Reduced from 30 (each shard is smaller)

    strategy:
      fail-fast: false
      matrix:
        browser: [chromium, firefox, webkit]
        shard: [1, 2, 3, 4]

    defaults:
      run:
        working-directory: website/src

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: |
            website/package-lock.json
            website/src/package-lock.json

      - name: Get Playwright version
        id: playwright-version
        run: echo "version=$(npm list @playwright/test --depth=0 --json | jq -r '.dependencies["@playwright/test"].version')" >> $GITHUB_OUTPUT
        working-directory: website

      # Cache key includes browser type for selective caching
      - name: Cache Playwright browsers
        uses: actions/cache@v4
        id: playwright-cache
        with:
          path: ~/.cache/ms-playwright
          key: playwright-${{ matrix.browser }}-${{ runner.os }}-${{ steps.playwright-version.outputs.version }}

      - name: Install test dependencies
        run: npm ci
        working-directory: website

      - name: Install app dependencies
        run: npm ci

      # Install only the browser needed for this job
      - name: Install Playwright browser (${{ matrix.browser }})
        if: steps.playwright-cache.outputs.cache-hit != 'true'
        run: npx playwright install --with-deps ${{ matrix.browser }}
        working-directory: website

      - name: Install browser dependencies
        if: steps.playwright-cache.outputs.cache-hit == 'true'
        run: npx playwright install-deps ${{ matrix.browser }}
        working-directory: website

      - name: Build application
        run: npm run build

      # Run tests for this specific browser and shard
      - name: Run Playwright tests (shard ${{ matrix.shard }}/4)
        run: npx playwright test --config=tests/playwright.config.ts --project=${{ matrix.browser }} --shard=${{ matrix.shard }}/4
        working-directory: website
        env:
          CI: true
          PLAYWRIGHT_BASE_URL: http://localhost:3000

      # Upload blob report for this shard
      - name: Upload blob report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: blob-report-${{ matrix.browser }}-${{ matrix.shard }}
          path: website/tests/blob-report
          retention-days: 1

  # Merge all blob reports into single HTML report
  merge-reports:
    name: Merge Reports
    needs: test
    runs-on: ubuntu-latest
    if: always()

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: website/package-lock.json

      - name: Install dependencies
        run: npm ci
        working-directory: website

      # Download all blob reports
      - name: Download blob reports
        uses: actions/download-artifact@v4
        with:
          path: all-blob-reports
          pattern: blob-report-*
          merge-multiple: true

      # Merge all blob reports into single HTML report
      - name: Merge reports
        run: npx playwright merge-reports --reporter html all-blob-reports
        working-directory: website

      # Upload final merged HTML report
      - name: Upload merged HTML report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report-merged
          path: website/playwright-report
          retention-days: 30

  # Quick smoke test for PRs (unchanged from Phase 1)
  smoke-test:
    name: Smoke Tests (Quick)
    runs-on: ubuntu-latest
    timeout-minutes: 10
    if: github.event_name == 'pull_request'

    defaults:
      run:
        working-directory: website/src

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: |
            website/package-lock.json
            website/src/package-lock.json

      - name: Get Playwright version
        id: playwright-version
        run: echo "version=$(npm list @playwright/test --depth=0 --json | jq -r '.dependencies["@playwright/test"].version')" >> $GITHUB_OUTPUT
        working-directory: website

      - name: Cache Playwright browsers
        uses: actions/cache@v4
        id: playwright-cache
        with:
          path: ~/.cache/ms-playwright
          key: playwright-chromium-${{ runner.os }}-${{ steps.playwright-version.outputs.version }}

      - name: Install test dependencies
        run: npm ci
        working-directory: website

      - name: Install app dependencies
        run: npm ci

      - name: Install Playwright Chromium
        if: steps.playwright-cache.outputs.cache-hit != 'true'
        run: npx playwright install --with-deps chromium
        working-directory: website

      - name: Install browser dependencies
        if: steps.playwright-cache.outputs.cache-hit == 'true'
        run: npx playwright install-deps chromium
        working-directory: website

      - name: Build application
        run: npm run build

      - name: Run smoke tests (Chromium only)
        run: npx playwright test --config=tests/playwright.config.ts --project=chromium navigation.spec.ts home-sections.spec.ts
        working-directory: website
        env:
          CI: true
          PLAYWRIGHT_BASE_URL: http://localhost:3000

      - name: Upload smoke test results
        uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: smoke-test-results
          path: website/tests/test-results/
          retention-days: 7
```

#### 2.2 Disable Old Workflow

**Rename `.github/workflows/playwright-tests.yml` to `.github/workflows/playwright-tests.yml.disabled`**

Or add condition to disable:
```yaml
# At top of old workflow file
on:
  # Disabled - using playwright-parallel.yml
  workflow_dispatch:
    inputs:
      force:
        description: 'Force run old workflow'
        required: false
        default: 'false'

jobs:
  test:
    if: github.event.inputs.force == 'true'
    # ... rest of workflow
```

### Testing Strategy

#### Validation Steps
1. **Create feature branch**:
   ```bash
   cd repos/blueprint
   git checkout -b enhancement/phase2-parallelization
   git worktree add ../phase2-parallelization enhancement/phase2-parallelization
   cd ../phase2-parallelization
   ```

2. **Add new workflow and disable old**:
   ```bash
   # Create new parallel workflow
   git add .github/workflows/playwright-parallel.yml

   # Disable old workflow
   git mv .github/workflows/playwright-tests.yml .github/workflows/playwright-tests.yml.disabled

   git commit -m "Phase 2: Implement parallel test execution

- Add matrix strategy: 4 shards × 3 browsers = 12 parallel jobs
- Reduce timeout to 15 minutes (from 30)
- Implement blob report merging
- Cache browsers per browser type
- Install only needed browser per job
- Expected 60-80% time reduction"
   git push -u origin enhancement/phase2-parallelization
   ```

3. **Monitor parallel execution**:
   - Open PR
   - Watch Actions tab for matrix jobs
   - Verify 12 jobs run in parallel
   - Check merged report artifact

#### Expected Behavior
- **Matrix jobs**: 12 jobs run in parallel (3 browsers × 4 shards)
- **Individual job time**: 3-5 minutes each
- **Total wall time**: ~5-8 minutes (vs ~20-25 minutes sequential)
- **Merge job**: <1 minute
- **Cache**: Each browser cached separately

#### Success Criteria
- [ ] All 12 matrix jobs start simultaneously
- [ ] Each job completes in <15 minutes (target: 3-5 minutes)
- [ ] Total wall time <10 minutes
- [ ] Merged report shows all test results
- [ ] All tests pass across all shards
- [ ] Browser caches work per browser type

### Rollback Plan

If parallel workflow has issues:

```bash
# Re-enable old workflow
git mv .github/workflows/playwright-tests.yml.disabled .github/workflows/playwright-tests.yml

# Remove parallel workflow
git rm .github/workflows/playwright-parallel.yml

git commit -m "Rollback to sequential workflow"
git push
```

### Expected Impact

| Optimization | Time Saved | Confidence |
|--------------|------------|------------|
| 4-way sharding | ~75% reduction | High |
| Browser matrix (3 parallel) | 3x speedup | High |
| Combined effect | 60-80% total | High |
| **Phase 1 + Phase 2** | **~15-20 minutes** | **High** |

**Total Time**: 30 minutes → ~8 minutes (73% reduction)

**Risk Level**: ⬇️⬇️ Medium - Matrix jobs are standard, but more complex to debug

---

## Phase 3: Smart Testing (Week 2)

### Objective
Implement intelligent test selection and skip unnecessary runs to save compute resources and further reduce PR feedback time.

### Prerequisites
- Phase 2 stable and merged to main/dev
- Parallel workflow proven reliable
- Team comfortable with matrix jobs

### Changes

#### 3.1 Add Path Filtering (`.github/workflows/playwright-parallel.yml`)

**Add change detection to skip tests when only docs changed:**

```yaml
name: Playwright E2E Tests (Parallel)

on:
  push:
    branches: [main, dev, feature/*, fix/*]
  pull_request:
    branches: [main, dev]
  workflow_dispatch:

jobs:
  # NEW: Detect what changed
  changes:
    name: Detect Changes
    runs-on: ubuntu-latest
    outputs:
      should-test: ${{ steps.filter.outputs.should-test }}
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Check for relevant changes
        uses: dorny/paths-filter@v3
        id: filter
        with:
          filters: |
            should-test:
              - 'website/src/**'
              - 'website/tests/**'
              - '.github/workflows/playwright-parallel.yml'
              - '!**/*.md'
              - '!**/docs/**'

  # CHANGED: Only run if relevant files changed
  test:
    name: Test (${{ matrix.browser }}, shard ${{ matrix.shard }})
    needs: changes
    if: needs.changes.outputs.should-test == 'true' || github.event_name == 'workflow_dispatch'
    runs-on: ubuntu-latest
    timeout-minutes: 15

    strategy:
      fail-fast: false
      matrix:
        browser: [chromium, firefox, webkit]
        shard: [1, 2, 3, 4]

    defaults:
      run:
        working-directory: website/src

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: |
            website/package-lock.json
            website/src/package-lock.json

      - name: Get Playwright version
        id: playwright-version
        run: echo "version=$(npm list @playwright/test --depth=0 --json | jq -r '.dependencies["@playwright/test"].version')" >> $GITHUB_OUTPUT
        working-directory: website

      - name: Cache Playwright browsers
        uses: actions/cache@v4
        id: playwright-cache
        with:
          path: ~/.cache/ms-playwright
          key: playwright-${{ matrix.browser }}-${{ runner.os }}-${{ steps.playwright-version.outputs.version }}

      - name: Install test dependencies
        run: npm ci
        working-directory: website

      - name: Install app dependencies
        run: npm ci

      - name: Install Playwright browser (${{ matrix.browser }})
        if: steps.playwright-cache.outputs.cache-hit != 'true'
        run: npx playwright install --with-deps ${{ matrix.browser }}
        working-directory: website

      - name: Install browser dependencies
        if: steps.playwright-cache.outputs.cache-hit == 'true'
        run: npx playwright install-deps ${{ matrix.browser }}
        working-directory: website

      - name: Build application
        run: npm run build

      - name: Run Playwright tests (shard ${{ matrix.shard }}/4)
        run: npx playwright test --config=tests/playwright.config.ts --project=${{ matrix.browser }} --shard=${{ matrix.shard }}/4
        working-directory: website
        env:
          CI: true
          PLAYWRIGHT_BASE_URL: http://localhost:3000

      - name: Upload blob report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: blob-report-${{ matrix.browser }}-${{ matrix.shard }}
          path: website/tests/blob-report
          retention-days: 1

  merge-reports:
    name: Merge Reports
    needs: test
    runs-on: ubuntu-latest
    if: always() && needs.test.result != 'skipped'

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: website/package-lock.json

      - name: Install dependencies
        run: npm ci
        working-directory: website

      - name: Download blob reports
        uses: actions/download-artifact@v4
        with:
          path: all-blob-reports
          pattern: blob-report-*
          merge-multiple: true

      - name: Merge reports
        run: npx playwright merge-reports --reporter html all-blob-reports
        working-directory: website

      - name: Upload merged HTML report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report-merged
          path: website/playwright-report
          retention-days: 30

  # CHANGED: Enhanced smoke test with change detection
  smoke-test:
    name: Smoke Tests (Quick)
    needs: changes
    runs-on: ubuntu-latest
    timeout-minutes: 10
    if: |
      github.event_name == 'pull_request' &&
      (needs.changes.outputs.should-test == 'true' || github.event_name == 'workflow_dispatch')

    defaults:
      run:
        working-directory: website/src

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: |
            website/package-lock.json
            website/src/package-lock.json

      - name: Get Playwright version
        id: playwright-version
        run: echo "version=$(npm list @playwright/test --depth=0 --json | jq -r '.dependencies["@playwright/test"].version')" >> $GITHUB_OUTPUT
        working-directory: website

      - name: Cache Playwright browsers
        uses: actions/cache@v4
        id: playwright-cache
        with:
          path: ~/.cache/ms-playwright
          key: playwright-chromium-${{ runner.os }}-${{ steps.playwright-version.outputs.version }}

      - name: Install test dependencies
        run: npm ci
        working-directory: website

      - name: Install app dependencies
        run: npm ci

      - name: Install Playwright Chromium
        if: steps.playwright-cache.outputs.cache-hit != 'true'
        run: npx playwright install --with-deps chromium
        working-directory: website

      - name: Install browser dependencies
        if: steps.playwright-cache.outputs.cache-hit == 'true'
        run: npx playwright install-deps chromium
        working-directory: website

      - name: Build application
        run: npm run build

      - name: Run smoke tests (Chromium only)
        run: npx playwright test --config=tests/playwright.config.ts --project=chromium navigation.spec.ts home-sections.spec.ts
        working-directory: website
        env:
          CI: true
          PLAYWRIGHT_BASE_URL: http://localhost:3000

      - name: Upload smoke test results
        uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: smoke-test-results
          path: website/tests/test-results/
          retention-days: 7
```

#### 3.2 Optimize for PR-Specific Tests

**Add PR-only optimizations:**

```yaml
# Add this job for PRs only (even more aggressive optimization)
  pr-quick-feedback:
    name: PR Quick Feedback
    needs: changes
    runs-on: ubuntu-latest
    timeout-minutes: 5
    if: |
      github.event_name == 'pull_request' &&
      needs.changes.outputs.should-test == 'true'

    defaults:
      run:
        working-directory: website/src

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: |
            website/package-lock.json
            website/src/package-lock.json

      - name: Get Playwright version
        id: playwright-version
        run: echo "version=$(npm list @playwright/test --depth=0 --json | jq -r '.dependencies["@playwright/test"].version')" >> $GITHUB_OUTPUT
        working-directory: website

      - name: Cache Playwright browsers
        uses: actions/cache@v4
        id: playwright-cache
        with:
          path: ~/.cache/ms-playwright
          key: playwright-chromium-${{ runner.os }}-${{ steps.playwright-version.outputs.version }}

      - name: Install test dependencies
        run: npm ci
        working-directory: website

      - name: Install app dependencies
        run: npm ci

      - name: Install Playwright Chromium
        if: steps.playwright-cache.outputs.cache-hit != 'true'
        run: npx playwright install --with-deps chromium
        working-directory: website

      - name: Install browser dependencies
        if: steps.playwright-cache.outputs.cache-hit == 'true'
        run: npx playwright install-deps chromium
        working-directory: website

      - name: Build application
        run: npm run build

      # Run ONLY critical path tests for instant feedback
      - name: Run critical path tests only
        run: npx playwright test --config=tests/playwright.config.ts --project=chromium --grep "@critical"
        working-directory: website
        env:
          CI: true
          PLAYWRIGHT_BASE_URL: http://localhost:3000

      - name: Comment PR with quick feedback
        if: always()
        uses: actions/github-script@v7
        with:
          script: |
            const status = '${{ job.status }}';
            const emoji = status === 'success' ? '✅' : '❌';
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: `${emoji} **Quick Feedback** (critical path tests): ${status}\n\nFull test suite running in parallel...`
            });
```

#### 3.3 Update Test Files with Tags

**Add `@critical` tags to critical path tests** (example for `website/tests/e2e/navigation.spec.ts`):

```typescript
import { test, expect } from '@playwright/test';

test.describe('Navigation', () => {
  // Tag critical tests
  test('@critical should load homepage', async ({ page }) => {
    await page.goto('/');
    await expect(page).toHaveTitle(/Blueprint/);
  });

  test('@critical should navigate to features', async ({ page }) => {
    await page.goto('/');
    await page.click('a[href="/features"]');
    await expect(page).toHaveURL(/.*features/);
  });

  // Non-critical tests don't need tags
  test('should have working footer links', async ({ page }) => {
    await page.goto('/');
    // ... rest of test
  });
});
```

### Testing Strategy

#### Validation Steps
1. **Create feature branch**:
   ```bash
   cd repos/blueprint
   git checkout -b enhancement/phase3-smart-testing
   git worktree add ../phase3-smart-testing enhancement/phase3-smart-testing
   cd ../phase3-smart-testing
   ```

2. **Apply changes**:
   ```bash
   # Update workflow with path filtering
   git add .github/workflows/playwright-parallel.yml

   # Add @critical tags to tests
   git add website/tests/e2e/*.spec.ts

   git commit -m "Phase 3: Implement smart test selection

- Add path filtering to skip tests for docs-only changes
- Add PR quick feedback job (<5 min)
- Implement @critical test tags
- Skip full suite when only markdown changed
- Comment PR with instant feedback"
   git push -u origin enhancement/phase3-smart-testing
   ```

3. **Test scenarios**:
   - **Docs-only PR**: Change only README.md → tests should skip
   - **Code PR**: Change src file → full tests run
   - **Mixed PR**: Change src + docs → full tests run
   - **Critical path**: Tag some tests → quick feedback <5 min

#### Expected Behavior
- **Docs-only PR**: "All jobs skipped" message, <30 seconds
- **Code PR**: Full test suite runs as normal
- **Quick feedback**: <5 minutes for critical tests, PR comment posted
- **Full suite**: Runs in parallel after quick feedback

#### Success Criteria
- [ ] Docs-only PRs skip all test jobs
- [ ] Quick feedback job completes in <5 minutes
- [ ] PR comment appears with quick feedback status
- [ ] Full suite still runs for code changes
- [ ] Change detection works correctly

### Rollback Plan

```bash
# Remove path filtering and quick feedback job
git revert HEAD

# Or manually edit workflow to remove changes section and restore original test conditions
git checkout HEAD~1 .github/workflows/playwright-parallel.yml
git commit -m "Rollback Phase 3 smart testing"
git push
```

### Expected Impact

| Optimization | Time Saved | Confidence |
|--------------|------------|------------|
| Docs-only skip | 100% (when applicable) | High |
| Quick PR feedback | <5 min first feedback | Medium |
| Critical path tags | Faster PR iterations | High |
| **Phase 3 Additional** | **Variable (10-100%)** | **Medium** |

**Typical Savings**:
- Docs-only PR: ~8 minutes saved (100% skip)
- Code PR: No change (still runs full suite)
- PR feedback: From 8 min to <5 min for critical path

**Risk Level**: ⬇️ Low-Medium - Change detection is well-tested, but needs validation

---

## Phase 4: Advanced Optimizations (Week 3+)

### Objective
Evaluate and implement advanced strategies for maximum performance: containers, larger runners, reusable workflows.

### Prerequisites
- Phases 1-3 stable and merged
- Budget/cost approval for larger runners (if needed)
- Container registry access (if using containers)

### Changes

#### 4.1 Evaluate Container-Based Testing

**Create experimental container workflow** (`.github/workflows/playwright-container.yml`):

```yaml
name: Playwright E2E Tests (Container - Experimental)

on:
  workflow_dispatch:  # Manual trigger only for testing

jobs:
  test-container:
    name: Test Container (${{ matrix.browser }}, shard ${{ matrix.shard }})
    runs-on: ubuntu-latest
    timeout-minutes: 10  # Further reduced with containers

    # Use official Playwright Docker image (browsers pre-installed)
    container:
      image: mcr.microsoft.com/playwright:v1.40.0-jammy
      options: --user 1001

    strategy:
      fail-fast: false
      matrix:
        browser: [chromium, firefox, webkit]
        shard: [1, 2, 3, 4]

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: |
            website/package-lock.json
            website/src/package-lock.json

      - name: Install test dependencies
        run: npm ci
        working-directory: website

      - name: Install app dependencies
        run: npm ci
        working-directory: website/src

      # No browser installation needed - pre-installed in container!

      - name: Build application
        run: npm run build
        working-directory: website/src

      - name: Run Playwright tests (shard ${{ matrix.shard }}/4)
        run: npx playwright test --config=tests/playwright.config.ts --project=${{ matrix.browser }} --shard=${{ matrix.shard }}/4
        working-directory: website
        env:
          CI: true
          PLAYWRIGHT_BASE_URL: http://localhost:3000
          HOME: /root  # Container needs HOME set

      - name: Upload blob report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: blob-report-container-${{ matrix.browser }}-${{ matrix.shard }}
          path: website/tests/blob-report
          retention-days: 1

  merge-reports-container:
    name: Merge Container Reports
    needs: test-container
    runs-on: ubuntu-latest
    if: always()

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: website/package-lock.json

      - name: Install dependencies
        run: npm ci
        working-directory: website

      - name: Download blob reports
        uses: actions/download-artifact@v4
        with:
          path: all-blob-reports
          pattern: blob-report-container-*
          merge-multiple: true

      - name: Merge reports
        run: npx playwright merge-reports --reporter html all-blob-reports
        working-directory: website

      - name: Upload merged HTML report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report-container-merged
          path: website/playwright-report
          retention-days: 30

      - name: Performance comparison
        run: |
          echo "## Container Performance" >> $GITHUB_STEP_SUMMARY
          echo "Browser installation time: 0s (pre-installed)" >> $GITHUB_STEP_SUMMARY
          echo "Expected time savings: ~40-90s per job" >> $GITHUB_STEP_SUMMARY
```

#### 4.2 Evaluate Larger Runners (Cost Analysis Required)

**Create experimental workflow with larger runner** (`.github/workflows/playwright-large-runner.yml`):

```yaml
name: Playwright E2E Tests (Large Runner - Experimental)

on:
  workflow_dispatch:  # Manual trigger only for testing

jobs:
  test-large:
    name: Test Large (${{ matrix.browser }}, shard ${{ matrix.shard }})
    runs-on: ubuntu-latest-4-cores  # 4-core runner (costs 2x)
    timeout-minutes: 10

    strategy:
      fail-fast: false
      matrix:
        browser: [chromium, firefox, webkit]
        shard: [1, 2, 3, 4]

    defaults:
      run:
        working-directory: website/src

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: |
            website/package-lock.json
            website/src/package-lock.json

      - name: Get Playwright version
        id: playwright-version
        run: echo "version=$(npm list @playwright/test --depth=0 --json | jq -r '.dependencies["@playwright/test"].version')" >> $GITHUB_OUTPUT
        working-directory: website

      - name: Cache Playwright browsers
        uses: actions/cache@v4
        id: playwright-cache
        with:
          path: ~/.cache/ms-playwright
          key: playwright-${{ matrix.browser }}-${{ runner.os }}-${{ steps.playwright-version.outputs.version }}

      - name: Install test dependencies
        run: npm ci
        working-directory: website

      - name: Install app dependencies
        run: npm ci

      - name: Install Playwright browser (${{ matrix.browser }})
        if: steps.playwright-cache.outputs.cache-hit != 'true'
        run: npx playwright install --with-deps ${{ matrix.browser }}
        working-directory: website

      - name: Install browser dependencies
        if: steps.playwright-cache.outputs.cache-hit == 'true'
        run: npx playwright install-deps ${{ matrix.browser }}
        working-directory: website

      - name: Build application
        run: npm run build

      # Use more workers on larger runner
      - name: Run Playwright tests (4 workers, shard ${{ matrix.shard }}/4)
        run: npx playwright test --config=tests/playwright.config.ts --project=${{ matrix.browser }} --shard=${{ matrix.shard }}/4 --workers=4
        working-directory: website
        env:
          CI: true
          PLAYWRIGHT_BASE_URL: http://localhost:3000

      - name: Upload blob report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: blob-report-large-${{ matrix.browser }}-${{ matrix.shard }}
          path: website/tests/blob-report
          retention-days: 1

      - name: Performance metrics
        run: |
          echo "## Large Runner Performance" >> $GITHUB_STEP_SUMMARY
          echo "Workers: 4 (vs 2 on standard)" >> $GITHUB_STEP_SUMMARY
          echo "Expected speedup: ~30-40%" >> $GITHUB_STEP_SUMMARY
          echo "Cost multiplier: 2x" >> $GITHUB_STEP_SUMMARY
```

#### 4.3 Create Reusable Workflow

**Create reusable workflow** (`.github/workflows/playwright-reusable.yml`):

```yaml
name: Playwright Tests (Reusable)

on:
  workflow_call:
    inputs:
      browser:
        required: true
        type: string
      shard:
        required: true
        type: number
      total-shards:
        required: false
        type: number
        default: 4
      runner-type:
        required: false
        type: string
        default: 'ubuntu-latest'
      use-container:
        required: false
        type: boolean
        default: false

jobs:
  test:
    name: Test (${{ inputs.browser }}, shard ${{ inputs.shard }}/${{ inputs.total-shards }})
    runs-on: ${{ inputs.runner-type }}
    timeout-minutes: 15

    container: ${{ inputs.use-container && 'mcr.microsoft.com/playwright:v1.40.0-jammy' || '' }}

    defaults:
      run:
        working-directory: website/src

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: |
            website/package-lock.json
            website/src/package-lock.json

      - name: Get Playwright version
        if: ${{ !inputs.use-container }}
        id: playwright-version
        run: echo "version=$(npm list @playwright/test --depth=0 --json | jq -r '.dependencies["@playwright/test"].version')" >> $GITHUB_OUTPUT
        working-directory: website

      - name: Cache Playwright browsers
        if: ${{ !inputs.use-container }}
        uses: actions/cache@v4
        id: playwright-cache
        with:
          path: ~/.cache/ms-playwright
          key: playwright-${{ inputs.browser }}-${{ runner.os }}-${{ steps.playwright-version.outputs.version }}

      - name: Install test dependencies
        run: npm ci
        working-directory: website

      - name: Install app dependencies
        run: npm ci

      - name: Install Playwright browser
        if: ${{ !inputs.use-container && steps.playwright-cache.outputs.cache-hit != 'true' }}
        run: npx playwright install --with-deps ${{ inputs.browser }}
        working-directory: website

      - name: Install browser dependencies
        if: ${{ !inputs.use-container && steps.playwright-cache.outputs.cache-hit == 'true' }}
        run: npx playwright install-deps ${{ inputs.browser }}
        working-directory: website

      - name: Build application
        run: npm run build

      - name: Run Playwright tests
        run: npx playwright test --config=tests/playwright.config.ts --project=${{ inputs.browser }} --shard=${{ inputs.shard }}/${{ inputs.total-shards }}
        working-directory: website
        env:
          CI: true
          PLAYWRIGHT_BASE_URL: http://localhost:3000

      - name: Upload blob report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: blob-report-${{ inputs.browser }}-${{ inputs.shard }}
          path: website/tests/blob-report
          retention-days: 1
```

**Use reusable workflow** (`.github/workflows/playwright-main.yml`):

```yaml
name: Playwright E2E Tests (Main)

on:
  push:
    branches: [main, dev]
  pull_request:
    branches: [main, dev]
  workflow_dispatch:

jobs:
  # Matrix of reusable workflow calls
  chromium-tests:
    strategy:
      matrix:
        shard: [1, 2, 3, 4]
    uses: ./.github/workflows/playwright-reusable.yml
    with:
      browser: chromium
      shard: ${{ matrix.shard }}

  firefox-tests:
    strategy:
      matrix:
        shard: [1, 2, 3, 4]
    uses: ./.github/workflows/playwright-reusable.yml
    with:
      browser: firefox
      shard: ${{ matrix.shard }}

  webkit-tests:
    strategy:
      matrix:
        shard: [1, 2, 3, 4]
    uses: ./.github/workflows/playwright-reusable.yml
    with:
      browser: webkit
      shard: ${{ matrix.shard }}

  merge-reports:
    name: Merge Reports
    needs: [chromium-tests, firefox-tests, webkit-tests]
    runs-on: ubuntu-latest
    if: always()

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: website/package-lock.json

      - name: Install dependencies
        run: npm ci
        working-directory: website

      - name: Download blob reports
        uses: actions/download-artifact@v4
        with:
          path: all-blob-reports
          pattern: blob-report-*
          merge-multiple: true

      - name: Merge reports
        run: npx playwright merge-reports --reporter html all-blob-reports
        working-directory: website

      - name: Upload merged HTML report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report-merged
          path: website/playwright-report
          retention-days: 30
```

### Testing Strategy

#### Validation Steps
1. **Create experimental branch**:
   ```bash
   cd repos/blueprint
   git checkout -b enhancement/phase4-advanced
   git worktree add ../phase4-advanced enhancement/phase4-advanced
   cd ../phase4-advanced
   ```

2. **Add experimental workflows**:
   ```bash
   git add .github/workflows/playwright-container.yml
   git add .github/workflows/playwright-large-runner.yml
   git add .github/workflows/playwright-reusable.yml
   git add .github/workflows/playwright-main.yml

   git commit -m "Phase 4: Add advanced optimization experiments

- Container-based testing (browsers pre-installed)
- Larger runner evaluation (4-core)
- Reusable workflow pattern
- Manual trigger for cost analysis"
   git push -u origin enhancement/phase4-advanced
   ```

3. **Run experiments manually**:
   ```bash
   # From GitHub Actions UI
   # 1. Run playwright-container.yml → measure time vs Phase 2
   # 2. Run playwright-large-runner.yml → measure time + cost
   # 3. Compare results in spreadsheet
   ```

#### Cost Analysis

Create spreadsheet comparing:
- Standard runner (2-core): Baseline cost
- Large runner (4-core): 2x cost, ?% faster
- Container: Same cost, ?% faster (less browser install time)

**Decision matrix**:
```
IF (time_savings > 50% AND cost_increase < 2x):
  → Use larger runners for main/dev
  → Use standard for PRs

IF (container_speedup > 30%):
  → Switch to containers (no cost increase)

IF (neither):
  → Stick with Phase 2 optimizations
```

#### Success Criteria
- [ ] Container workflow completes successfully
- [ ] Large runner workflow completes successfully
- [ ] Reusable workflow pattern works
- [ ] Cost analysis spreadsheet created
- [ ] Decision made on which optimizations to adopt

### Rollback Plan

Phase 4 is experimental with manual triggers - no rollback needed unless you decide to adopt and it causes issues.

To disable experiments:
```bash
# Remove experimental workflows
git rm .github/workflows/playwright-container.yml
git rm .github/workflows/playwright-large-runner.yml
git commit -m "Remove Phase 4 experiments"
git push
```

### Expected Impact

| Strategy | Time Saved | Cost Impact | Confidence |
|----------|------------|-------------|------------|
| Container-based | 40-90s/job | None | High |
| 4-core runner | 30-40% | +100% cost | Medium |
| Reusable workflow | Maintainability | None | High |
| **Phase 4 Adoption** | **Varies** | **Varies** | **TBD** |

**Recommendation**:
1. Adopt containers immediately (free speedup)
2. Use 4-core runners for main/dev only if budget allows
3. Use reusable workflow pattern for maintainability

**Risk Level**: ⬇️⬇️⬇️ Low - All are opt-in experiments with manual triggers

---

## Implementation Checklist

### Phase 1 (Days 1-2)
- [ ] Create worktree: `git worktree add ../phase1-caching enhancement/phase1-caching`
- [ ] Update `playwright.config.ts` (workers: 1 → 2, add blob reporter)
- [ ] Update `playwright-tests.yml` (npm + browser caching)
- [ ] Update `build-deploy.yml` (npm caching, npm install → ci)
- [ ] Commit and push changes
- [ ] Create PR to dev/main
- [ ] Monitor first run (no cache)
- [ ] Monitor second run (cache hits)
- [ ] Verify 2-4 minute improvement
- [ ] Merge to main

### Phase 2 (Days 3-5)
- [ ] Create worktree: `git worktree add ../phase2-parallelization enhancement/phase2-parallelization`
- [ ] Create `playwright-parallel.yml` (matrix strategy)
- [ ] Disable old workflow (`playwright-tests.yml.disabled`)
- [ ] Commit and push changes
- [ ] Create PR to dev/main
- [ ] Monitor 12 parallel jobs
- [ ] Verify <10 minute total time
- [ ] Check merged report
- [ ] Merge to main

### Phase 3 (Week 2)
- [ ] Create worktree: `git worktree add ../phase3-smart-testing enhancement/phase3-smart-testing`
- [ ] Add path filtering to workflow
- [ ] Add PR quick feedback job
- [ ] Tag critical tests with `@critical`
- [ ] Commit and push changes
- [ ] Create docs-only PR → verify skip
- [ ] Create code PR → verify runs
- [ ] Check quick feedback timing
- [ ] Merge to main

### Phase 4 (Week 3+)
- [ ] Create worktree: `git worktree add ../phase4-advanced enhancement/phase4-advanced`
- [ ] Add `playwright-container.yml`
- [ ] Add `playwright-large-runner.yml`
- [ ] Add `playwright-reusable.yml`
- [ ] Commit experimental workflows
- [ ] Manually trigger container workflow
- [ ] Manually trigger large runner workflow
- [ ] Create cost analysis spreadsheet
- [ ] Make adoption decision
- [ ] Implement chosen strategy
- [ ] Merge to main

---

## Risk Assessment

| Phase | Risk Level | Mitigation |
|-------|------------|------------|
| **Phase 1** | ⬇️ Low | Standard practice, easy rollback |
| **Phase 2** | ⬇️⬇️ Medium | Matrix jobs proven, but complex to debug |
| **Phase 3** | ⬇️ Low-Medium | Path filtering well-tested |
| **Phase 4** | ⬇️⬇️⬇️ Low | Opt-in experiments, manual triggers |

### Common Risks

**Risk**: Cache corruption
- **Mitigation**: Version cache keys, easy to bust cache
- **Rollback**: Clear Actions cache in GitHub settings

**Risk**: Matrix job hangs
- **Mitigation**: 15-minute timeout per job
- **Rollback**: Revert to sequential workflow

**Risk**: Flaky tests in parallel
- **Mitigation**: 2 retries in CI, fullyParallel config
- **Rollback**: Reduce workers or shards

**Risk**: Cost overrun (Phase 4)
- **Mitigation**: Manual triggers only, cost analysis first
- **Rollback**: Disable experimental workflows

---

## Performance Targets

### Current Baseline
- **Full test suite**: ~20-25 minutes (all browsers, all tests)
- **PR smoke test**: ~8-10 minutes
- **Build + deploy**: ~5-7 minutes
- **Browser install**: ~60-90 seconds
- **npm install**: ~50 seconds

### Phase 1 Targets
- **Full suite**: ~15-18 minutes (-25% from workers + caching)
- **Smoke test**: ~5-6 minutes
- **Build + deploy**: ~4-5 minutes
- **Browser install**: 0 seconds (cached)
- **npm install**: 0 seconds (cached)

### Phase 2 Targets
- **Full suite**: ~6-8 minutes (-70% from sharding + matrix)
- **Smoke test**: ~3-5 minutes
- **Build + deploy**: ~4-5 minutes (unchanged)
- **Wall time**: <10 minutes total

### Phase 3 Targets
- **Docs-only PR**: <30 seconds (skipped)
- **Quick feedback**: <5 minutes (critical tests only)
- **Full suite**: ~6-8 minutes (unchanged from Phase 2)
- **Resource savings**: ~50% (fewer unnecessary runs)

### Phase 4 Targets (If Adopted)
- **Container**: ~4-6 minutes (-30% from faster setup)
- **Large runner**: ~3-5 minutes (-40% from more workers)
- **Combined**: Potentially <5 minutes total

---

## Next Steps

1. **Review this plan** with team
2. **Approve budget** for potential cost increases (Phase 4)
3. **Begin Phase 1** implementation
4. **Schedule** weekly checkpoints
5. **Document** results after each phase

---

## Command Reference

### Git Worktree Setup
```bash
# Phase 1
git worktree add ../phase1-caching enhancement/phase1-caching
cd ../phase1-caching

# Phase 2
git worktree add ../phase2-parallelization enhancement/phase2-parallelization
cd ../phase2-parallelization

# Phase 3
git worktree add ../phase3-smart-testing enhancement/phase3-smart-testing
cd ../phase3-smart-testing

# Phase 4
git worktree add ../phase4-advanced enhancement/phase4-advanced
cd ../phase4-advanced

# Cleanup (after merging)
git worktree remove ../phase1-caching
git worktree remove ../phase2-parallelization
git worktree remove ../phase3-smart-testing
git worktree remove ../phase4-advanced
```

### Testing Commands
```bash
# Trigger workflow manually
gh workflow run playwright-parallel.yml

# Watch workflow run
gh run watch

# View workflow logs
gh run view --log

# List workflow runs
gh run list --workflow=playwright-parallel.yml
```

### Rollback Commands
```bash
# Revert last commit
git revert HEAD
git push

# Revert specific file
git checkout HEAD~1 .github/workflows/playwright-parallel.yml
git commit -m "Rollback workflow changes"
git push

# Emergency: disable workflow
# Edit .github/workflows/playwright-parallel.yml:
# Change 'on: push:' to 'on: workflow_dispatch:'
```

---

## Conclusion

This 4-phase plan provides a systematic approach to optimizing GitHub Actions CI from ~30 minutes to <10 minutes (potentially <5 minutes with Phase 4).

**Key Success Factors**:
1. **Incremental adoption** - Each phase builds on previous
2. **Low risk** - Easy rollback at every step
3. **Measurable** - Clear metrics for each phase
4. **Cost-conscious** - Evaluate ROI before expensive optimizations
5. **Maintainable** - Reusable patterns, clear documentation

**Total Expected Improvement**: 60-80% time reduction with high confidence
