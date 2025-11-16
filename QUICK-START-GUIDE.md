# Quick Start Guide: Building NeetCode from Scratch
## Get Up and Running in 30 Minutes

This guide gets you started quickly. For deep understanding, read the full [Implementation Guide](./NEETCODE-IMPLEMENTATION-GUIDE.md).

---

## Prerequisites

**Required**:
- Git installed
- Node.js 18+ (for automation scripts)
- Text editor (VS Code recommended)
- GitHub account

**Recommended**:
- Basic understanding of algorithms
- Familiarity with at least one programming language (Python, Java, or JavaScript)
- 5-10 hours per week for 6 weeks

**Optional**:
- LeetCode account (to test solutions)
- JSON editor/validator

---

## 30-Minute Quickstart

### Step 1: Initialize Repository (5 min)

```bash
# Create project
mkdir neetcode-mini
cd neetcode-mini
git init

# Create directory structure
mkdir -p docs/adrs docs/comparisons docs/checkpoints
mkdir -p python java cpp javascript
mkdir -p articles hints
mkdir -p scripts tests tools

# Initialize package.json
npm init -y
npm install prettier --save-dev

# Create .gitignore
cat > .gitignore << EOF
node_modules/
.DS_Store
*.log
EOF

# Initial commit
git add .
git commit -m "Initial project structure"
```

**Verify**: Run `ls -la` and see all directories created.

---

### Step 2: Create Problem Registry (10 min)

Create `.problemSiteData.json`:

```json
[
  {
    "problem": "Two Sum",
    "pattern": "Arrays & Hashing",
    "link": "two-sum",
    "video": "KLlXCFG5TnA",
    "difficulty": "Easy",
    "code": "0001-two-sum",
    "neetcode150": true,
    "blind75": true,
    "python": false,
    "java": false,
    "cpp": false,
    "javascript": false
  },
  {
    "problem": "Contains Duplicate",
    "pattern": "Arrays & Hashing",
    "link": "contains-duplicate",
    "video": "3OamzN90kPg",
    "difficulty": "Easy",
    "code": "0217-contains-duplicate",
    "neetcode150": true,
    "blind75": false,
    "python": false,
    "java": false,
    "cpp": false,
    "javascript": false
  }
]
```

**Verify**: `cat .problemSiteData.json | python -m json.tool` (should output formatted JSON)

---

### Step 3: Add First Solution (5 min)

Create `python/0001-two-sum.py`:

```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        prevMap = {}  # val -> index

        for i, n in enumerate(nums):
            diff = target - n
            if diff in prevMap:
                return [prevMap[diff], i]
            prevMap[n] = i
```

Update metadata:
```json
{
  "code": "0001-two-sum",
  ...
  "python": true  // Change this
}
```

**Verify**: Solution runs on LeetCode.

---

### Step 4: Create First Article (10 min)

Create `articles/two-sum.md`:

```markdown
## 1. Brute Force

::tabs-start

```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        for i in range(len(nums)):
            for j in range(i + 1, len(nums)):
                if nums[i] + nums[j] == target:
                    return [i, j]
\`\`\`

::tabs-end

### Time & Space Complexity

- Time complexity: $O(n^2)$
- Space complexity: $O(1)$

---

## 2. Hash Map

::tabs-start

```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        prevMap = {}

        for i, n in enumerate(nums):
            diff = target - n
            if diff in prevMap:
                return [prevMap[diff], i]
            prevMap[n] = i
\`\`\`

::tabs-end

### Time & Space Complexity

- Time complexity: $O(n)$
- Space complexity: $O(n)$
```

**Verify**: Opens correctly in Markdown viewer.

---

## Next Steps: Full Implementation

### Week 1: Core Data Structure
- [ ] Complete Phase 1 (4 commits)
- [ ] Add 5 solutions across 2 languages
- [ ] Write ADR-001 (Problem Registry Design)
- [ ] Write ADR-002 (File Naming Convention)
- [ ] Complete Checkpoint 1

**Time**: 8-12 hours

---

### Week 2: Content Generation
- [ ] Complete Phase 2 (5 commits)
- [ ] Write 3 complete articles
- [ ] Create hint system
- [ ] Write ADR-003 (Article Format)
- [ ] Complete Checkpoint 2

**Time**: 10-15 hours

---

### Week 3: Automation
- [ ] Complete Phase 3 (4 commits)
- [ ] Build README generator
- [ ] Build file normalizer
- [ ] Build link validator
- [ ] Complete Checkpoint 3

**Time**: 8-12 hours

---

### Week 4: Content Expansion
- [ ] Complete Phase 4 (4 commits)
- [ ] Add 10 more solutions
- [ ] Write 10 articles
- [ ] Implement pattern categories
- [ ] Complete Checkpoint 4

**Time**: 20-30 hours

---

### Week 5: Advanced Features
- [ ] Complete Phase 5 (4 commits)
- [ ] Add video links
- [ ] Build article generator
- [ ] Implement curated lists
- [ ] Complete Checkpoint 5

**Time**: 8-12 hours

---

### Week 6: CI/CD & Deployment
- [ ] Complete Phase 6 (4 commits)
- [ ] GitHub Actions for README
- [ ] PR validation workflow
- [ ] Pre-commit hooks
- [ ] Deploy to GitHub Pages
- [ ] Complete Checkpoint 6

**Time**: 6-10 hours

---

## Key Commands Reference

### Development

```bash
# Format code
npm run format

# Validate JSON
cat .problemSiteData.json | python -m json.tool

# Generate README
node scripts/updateCompletionTable.js

# Validate links
node scripts/verifyLinks.js

# Normalize filenames
node scripts/normalizeFilenames.js
```

### Testing

```bash
# Test a solution (custom script)
python tools/testSolution.py python/0001-two-sum.py

# Validate metadata
node tools/validateMetadata.js

# Coverage report
node tools/coverageReport.js
```

### Git Workflow

```bash
# Standard workflow
git checkout -b feature/add-problem-123
# ... make changes ...
git add .
git commit -m "[Phase X.Y] Add problem 123 - Two Sum

See docs/adrs/ADR-XXX.md for decision rationale."
git push origin feature/add-problem-123
```

---

## Common Issues & Solutions

### Issue 1: JSON Parse Error

**Error**: `Unexpected token } in JSON`

**Solution**:
```bash
# Validate JSON
cat .problemSiteData.json | python -m json.tool
# Fix the syntax error shown
```

---

### Issue 2: File Not Found

**Error**: `updateCompletionTable.js: no such file`

**Solution**:
```bash
# Check you're in project root
pwd
# Should show: /path/to/neetcode-mini

# Verify file exists
ls scripts/
```

---

### Issue 3: Markdown Not Rendering

**Error**: Custom syntax `::tabs-start` not showing

**Solution**:
- This is expected on GitHub (shows all languages)
- Works on custom website with parser
- For now, this is fine

---

### Issue 4: Git Merge Conflicts in JSON

**Error**: Merge conflict in `.problemSiteData.json`

**Solution**:
```bash
# JSON conflicts are tricky - use theirs or ours
git checkout --theirs .problemSiteData.json
# Or manually fix in editor

# Validate after fixing
cat .problemSiteData.json | python -m json.tool
```

---

## Learning Resources

### Essential Reading
1. [Implementation Guide](./NEETCODE-IMPLEMENTATION-GUIDE.md) - Full details
2. [Historical Timeline](./HISTORICAL-TIMELINE.md) - Industry context
3. [ADR Template](./docs/adrs/ADR-TEMPLATE.md) - How to document decisions

### Code References
- Original NeetCode: `/home/user/leetcode/`
- Your implementation: `./`

### Community
- GitHub Issues: For questions
- Discussions: For sharing progress
- PRs: For contributions

---

## Success Metrics

### After Week 1
- ✅ 5 solutions working on LeetCode
- ✅ JSON metadata for 10 problems
- ✅ Directory structure complete
- ✅ Understanding of data schema

### After Week 3
- ✅ 15 solutions
- ✅ 5 articles
- ✅ README auto-generates
- ✅ Automation scripts working

### After Week 6
- ✅ 50+ solutions
- ✅ 20+ articles
- ✅ CI/CD pipeline working
- ✅ Deployed site
- ✅ Deep understanding of platform architecture

---

## FAQ

**Q: Do I need to solve all problems myself?**
A: For learning, solve 20-30 core problems yourself. Others can be copied (with attribution) to build the platform.

**Q: Can I use a different language?**
A: Yes! Start with Python (easiest) or any language you know. Add more later.

**Q: How long will this take?**
A: 50-70 hours for full implementation (6 weeks at 10 hours/week). Can be faster if you skip some solutions.

**Q: What if I get stuck?**
A:
1. Re-read the ADR for that decision
2. Check the checkpoint questions
3. Look at NeetCode's implementation
4. Ask in GitHub Discussions

**Q: Can I skip writing ADRs?**
A: You can, but you'll learn less. ADRs force you to think about *why*, not just *what*.

---

## What You'll Learn

### Technical Skills
- JSON schema design
- File system operations (Node.js)
- Markdown formatting
- Git workflow
- CI/CD (GitHub Actions)
- Algorithm optimization

### System Design
- Metadata-driven architecture
- Automation design
- Scalability considerations
- Convention over configuration

### Software Engineering
- ADR (Architecture Decision Records)
- Testing strategies
- Code organization
- Documentation

### Algorithms
- 50+ LeetCode problems solved
- Pattern recognition (Arrays, Trees, DP, etc.)
- Complexity analysis

---

## Motivation

### Why Build This?

**Career**:
- Portfolio project (shows system design + algorithms)
- Teaching experience (articles, explanations)
- Open source contribution

**Learning**:
- Deep understanding > surface knowledge
- Learn by building, not just using
- Reasoning-based learning sticks

**Community**:
- Help others learn algorithms
- Share your unique explanations
- Build something useful

---

## Your First Commit

Let's make it official:

```bash
# Stage everything
git add .

# Commit with message
git commit -m "[Phase 1.1] Initial project setup

- Created directory structure
- Added problem registry schema
- Added first problem: Two Sum
- Completed quickstart guide

See NEETCODE-IMPLEMENTATION-GUIDE.md for full plan."

# Create GitHub repo and push
gh repo create neetcode-mini --public --source=. --remote=origin --push
# Or manually: create repo on GitHub, then:
git remote add origin https://github.com/YOUR_USERNAME/neetcode-mini.git
git branch -M main
git push -u origin main
```

---

## Celebration Checkpoints

### After First Commit ✅
You've started! Share your progress:
- Tweet: "Started building NeetCode from scratch! #100DaysOfCode"
- Blog: "Day 1: Setting up architecture"

### After First Solution ✅
You can solve + explain algorithms:
- Test on LeetCode: Submit and verify
- Explain to a friend

### After First Article ✅
You can teach:
- Share article on social media
- Help someone with this problem

### After First Script ✅
You can automate:
- Watch it generate README
- Feel the power of automation

### After Full Implementation ✅
You built a platform:
- Add to portfolio
- Write case study blog post
- Help others with their implementation
- Consider adding features (visualizations, tests, etc.)

---

## Ready to Start?

```bash
# Clone this guide
git clone https://github.com/neetcode-gh/leetcode.git neetcode-reference
cd neetcode-reference

# Read the guide
cat NEETCODE-IMPLEMENTATION-GUIDE.md

# Start your own
mkdir ../neetcode-mini
cd ../neetcode-mini
# Follow Step 1 above
```

**Good luck! Remember: Start small, learn deeply, build consistently.** 🚀

---

**Guide Version**: 1.0
**Last Updated**: 2025-01-16
**Estimated Time to Complete**: 50-70 hours over 6 weeks
**Difficulty**: ⭐⭐⭐⭐☆ (Intermediate to Advanced)
