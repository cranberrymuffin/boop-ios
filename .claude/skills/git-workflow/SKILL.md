---
name: git-workflow
description: Branch naming, commit message format and push steps for boop-ios. Use when creating a branch, committing, pushing or merging.
---

## Git Workflow

### Branch Naming Convention

Use descriptive, ALL-CAPS prefixes for feature branches:

```
FIX-<issue-description>          # Bug fixes
ADD-<feature-name>                # New features
UPDATE-<component-name>           # Updates to existing features
REFACTOR-<component-name>         # Code refactoring
```

**Examples:**
- `FIX-TIMELINE-HEADER-ERROR`
- `ADD-PHOTO-SHARING`
- `UPDATE-BLUETOOTH-PROTOCOL`
- `REFACTOR-DATA-LAYER`

### Workflow Steps

**1. Create Feature Branch**
```bash
git checkout main
git pull
git checkout -b FIX-YOUR-FEATURE-NAME
```

**2. Make Changes & Commit**
```bash
# Stage specific files (avoid staging .claude settings)
git add boop-ios/BoopTimelineView.swift boop-ios/model/Contact.swift

# Commit with detailed message
git commit -m "$(cat <<'EOF'
Brief summary of change (50 chars or less)

Detailed explanation of what changed and why. Include:
- What problem this solves
- What changes were made
- Any technical details worth noting

Changes:
- Bullet point list of specific changes
- File-level changes if relevant

Written with help from Claude.
EOF
)"
```

**3. Push & Set Upstream**
```bash
# First push - set upstream tracking
git push -u origin FIX-YOUR-FEATURE-NAME

# Subsequent pushes
git push
```

**4. Merge**
- Don't open a pull request without asking first. Push the branch or merge as directed.

**5. Sync Main**
```bash
git checkout main
git pull
```

### Commit Best Practices

- **Atomic commits:** Each commit should represent a single logical change
- **Descriptive messages:** Explain the "why" not just the "what"
- **Attribution:** No Co-Authored-By trailer; end with "Written with help from Claude."
- **File selection:** Don't commit `.claude/settings.local.json` (local config only)
- **Build verification:** Ensure code builds before committing

### Common Commands

```bash
# Check current status
git status

# View recent commits
git log --oneline -5

# View changes before staging
git diff

# View staged changes
git diff --cached

# Unstage files
git restore --staged <file>

# Discard local changes
git restore <file>
```
