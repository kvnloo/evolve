# Missing Files Report - Internal Link Fixes

This document lists all files referenced in markdown links that don't currently exist. These were identified during the internal link audit and cleanup on 2025-12-02.

## Priority 1: Core Documentation (High Impact)

### docs/getting-started.md
**Referenced by:**
- docs/reference/configuration.md (commented out)
- docs/installation.md (commented out)

**Purpose:** Quick start guide for new users to get up and running quickly.

### docs/troubleshooting.md
**Referenced by:**
- docs/installation.md

**Purpose:** Common issues and their solutions.

### docs/script-reference.md
**Referenced by:**
- docs/reference/configuration.md (commented out)

**Purpose:** Reference documentation for all scripts and command-line tools.

### claudedocs/quick-start-guide.md
**Referenced by:**
- claudedocs/quality-review.md

**Purpose:** First autonomous task tutorial for new users.

### claudedocs/faq.md
**Referenced by:**
- claudedocs/quality-review.md
- claudedocs/quick-fix-script.sh
- Multiple other claudedocs files

**Purpose:** Frequently asked questions about the Evolve framework.

## Priority 2: Advanced Documentation (Medium Impact)

### docs/guides/DEVELOPMENT.md
**Referenced by:**
- claudedocs/quality-review.md

**Purpose:** Developer guide for contributing to the project.

### docs/guides/RESEARCH.md
**Referenced by:**
- claudedocs/quality-review.md

**Purpose:** Research integration and methodology documentation.

### docs/guides/CONSTITUTIONAL-AI.md
**Referenced by:**
- claudedocs/quality-review.md

**Purpose:** Documentation on Constitutional AI principles and implementation.

### docs/guides/PERFORMANCE.md
**Referenced by:**
- claudedocs/quality-review.md

**Purpose:** Performance optimization techniques and benchmarks.

### docs/guides/DEV-SETUP.md
**Referenced by:**
- claudedocs/quality-review.md

**Purpose:** Development environment setup guide.

### docs/api/README.md
**Referenced by:**
- claudedocs/quality-review.md

**Purpose:** API reference documentation for extension developers.

### claudedocs/troubleshooting.md
**Referenced by:**
- claudedocs/quickstart-consolidation-log.md

**Purpose:** Detailed troubleshooting guide for common issues.

## Priority 3: Localization (Lower Priority)

### doc/AGENTS_ZH.md
**Referenced by:**
- docs/reference/ccpm-agents.md (commented out)

**Purpose:** Chinese translation of agent documentation.

### doc/COMMANDS_ZH.md
**Referenced by:**
- docs/reference/ccpm-commands.md (commented out)

**Purpose:** Chinese translation of command documentation.

## Files That Were Relocated (No Action Needed)

These files were referenced but have been moved to different locations:

- research/CONTINUOUS-PLANNING-REPORT.md → moved to claudedocs/
- research/EXECUTIVE-SUMMARY.md → moved to claudedocs/
- research/findings/architecture-analysis.md → consolidated into docs/architecture.md

## Fixed Links Summary

All broken internal links have been addressed by either:
1. Updating the path to point to the correct existing file
2. Commenting out the link with a note that the file needs to be created
3. Adding "(to be created)" notation for clarity

## Next Steps

1. **Prioritize** which missing documentation files to create based on user needs
2. **Create** the Priority 1 files first (getting-started, troubleshooting, faq)
3. **Validate** all links work correctly after files are created
4. **Consider** whether localization (Priority 3) is needed for your user base

## Notes

- All absolute paths containing usernames have been avoided per path-standards.md
- Links to existing files in .claude/context/ have been verified and are correct
- CONTRIBUTING.md and SECURITY.md exist at the root level and links are correct
