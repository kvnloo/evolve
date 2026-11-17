# Build Optimization Plan Summary

**Transform GitHub Actions CI from 30-minute sequential execution to <10 minutes with 4-way sharding, browser matrix parallelization, and intelligent caching**

## Key Phases

### 1. Quick Wins (Day 1-2): Foundation Caching → 25% reduction
- Add npm dependency caching (~50s savings)
- Add Playwright browser caching (~40-90s savings)
- Increase CI workers from 1 to 2 (utilize 2 cores)
- Switch `npm install` to `npm ci` in build workflow
- Install only needed browsers per job
- **Expected Savings**: 2-4 minutes per run
- **Risk**: ⬇️ Low - Standard practice, easy rollback

### 2. Parallelization (Day 3-5): Matrix Execution → 70% total reduction
- Implement 4-way test sharding (12 parallel jobs total)
- Browser matrix: chromium, firefox, webkit run simultaneously
- Blob reporter with merge job for unified results
- Reduce timeout from 30 to 15 minutes per job
- Browser-specific caching for parallel efficiency
- **Expected Savings**: 15-20 minutes (30min → 6-8min wall time)
- **Risk**: ⬇️⬇️ Medium - Matrix jobs proven but complex to debug

### 3. Smart Testing (Week 2): Intelligent Selection → Variable savings
- Path filtering to skip tests for docs-only changes
- PR quick feedback job (<5 min for critical tests)
- `@critical` test tags for instant feedback
- Skip full suite when only markdown/docs changed
- Auto-comment PR with quick feedback status
- **Expected Savings**: 10-100% depending on change type (docs-only: 8min saved)
- **Risk**: ⬇️ Low-Medium - Change detection well-tested

### 4. Advanced (Week 3+): Experimental Optimization → TBD
- Evaluate container-based testing (browsers pre-installed, ~40-90s savings)
- Test 4-core runners (30-40% faster, 2x cost)
- Implement reusable workflow patterns for maintainability
- Cost-benefit analysis before adoption
- Manual triggers for experiments (zero risk to main workflows)
- **Expected Savings**: Variable (containers: free 30%, large runners: paid 40%)
- **Risk**: ⬇️⬇️⬇️ Low - Opt-in experiments only

## Immediate Actions

1. **Create Phase 1 worktree**:
   ```bash
   cd repos/blueprint
   git worktree add ../phase1-caching enhancement/phase1-caching
   cd ../phase1-caching
   ```

2. **Apply Phase 1 changes**:
   - Update `website/tests/playwright.config.ts` (workers: 1→2, add blob reporter)
   - Update `.github/workflows/playwright-tests.yml` (add caching)
   - Update `.github/workflows/build-deploy.yml` (add caching, npm ci)

3. **Commit and test**:
   ```bash
   git add .
   git commit -m "Phase 1: Add caching and increase workers to 2"
   git push -u origin enhancement/phase1-caching
   # Create PR and monitor both runs (first uncached, second cached)
   ```

## Decisions Needed

1. **Phase 1 (No approval needed)**:
   - Standard practice, zero cost increase, minimal risk

2. **Phase 2 (Recommend approval)**:
   - 12 parallel jobs = 12x compute (same cost, runs concurrently)
   - GitHub Actions free tier: 2000 min/month (sufficient for most projects)
   - Paid plans: No increase (wall time decreases)

3. **Phase 3 (No approval needed)**:
   - Reduces unnecessary runs, actually saves costs
   - Path filtering skips tests when safe to do so

4. **Phase 4 (Approval required for large runners only)**:
   - **Container-based**: FREE, recommend immediate adoption after Phase 2 proves stable
   - **4-core runners**: 2x cost, need budget approval
   - **Decision point**: After cost analysis spreadsheet (Week 3)

## Blockers

None identified. All phases can proceed independently:
- **Phase 1**: No dependencies, start immediately
- **Phase 2**: Requires Phase 1 stable (2-3 days)
- **Phase 3**: Requires Phase 2 stable (1 week)
- **Phase 4**: Experimental, manual trigger only

**Potential blockers**:
- GitHub Actions minutes quota (check current usage)
- Team availability for PR reviews (each phase needs review)
- Budget approval for Phase 4 large runners (can skip if needed)

## Performance Summary

| Metric | Baseline | Phase 1 | Phase 2 | Phase 3 | Phase 4 |
|--------|----------|---------|---------|---------|---------|
| **Full test suite** | 20-25 min | 15-18 min | 6-8 min | 6-8 min | 3-6 min |
| **PR smoke test** | 8-10 min | 5-6 min | 3-5 min | <5 min | <3 min |
| **Docs-only PR** | 8-10 min | 5-6 min | 3-5 min | <30s | <30s |
| **Build + deploy** | 5-7 min | 4-5 min | 4-5 min | 4-5 min | 4-5 min |
| **Total improvement** | 0% | -25% | -70% | -70%+ | -80%+ |

## Next Step

```bash
# Begin Phase 1 immediately
cd repos/blueprint
git worktree add ../phase1-caching enhancement/phase1-caching
cd ../phase1-caching

# Follow detailed implementation in build-optimization-plan.md
```

**Timeline**:
- **Day 1-2**: Implement and test Phase 1
- **Day 3-5**: Implement and test Phase 2
- **Week 2**: Implement and test Phase 3
- **Week 3+**: Run Phase 4 experiments and make adoption decision

**Success Metrics**:
- Phase 1: 2-4 minutes saved, cache hit rate >90%
- Phase 2: <10 minute wall time, 12 parallel jobs
- Phase 3: Docs-only PRs skip in <30s
- Phase 4: Cost-benefit analysis shows positive ROI
