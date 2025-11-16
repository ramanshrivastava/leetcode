# ADR-XXX: [Decision Title]

**Status**: [Proposed | Accepted | Deprecated | Superseded]
**Date**: YYYY-MM-DD
**Commit**: [Git hash when implemented]
**Deciders**: [List who made this decision]
**Industry Parallel**: [Similar decision in real platforms]
**Related**: [Links to other ADRs]

---

## Context

### Problem Statement
[What problem are we solving? What is the current situation that requires a decision?]

### Requirements
[What must our solution accomplish?]
- Requirement 1
- Requirement 2
- ...

### Constraints
[What limitations do we face?]
- Constraint 1 (e.g., "Must work on GitHub")
- Constraint 2 (e.g., "No external dependencies")
- ...

### Assumptions
[What are we assuming to be true?]
- Assumption 1
- Assumption 2

---

## Decision

### What We're Doing

[Clear, concise statement of the decision]

### Implementation Details

[Technical specifics: data structures, algorithms, file formats, etc.]

```language
// Code example showing the decision
```

---

## Rationale

### Why This Approach?

**Reason 1**: [Explanation]
- Supporting detail
- Example or data point

**Reason 2**: [Explanation]
- Supporting detail
- Example or data point

### Alternatives Considered

#### Alternative A: [Name]
**Description**: [What it is]
**Pros**:
- ✅ Pro 1
- ✅ Pro 2

**Cons**:
- ❌ Con 1
- ❌ Con 2

**Why Rejected**: [Main reason]

---

#### Alternative B: [Name]
[Same structure as Alternative A]

---

#### Alternative C: [Name]
[Same structure as Alternative A]

---

## Comparison to Industry

### What Real Platforms Do

**LeetCode**:
- [How they handle this]
- [Why they made that choice]

**NeetCode**:
- [How they handle this]
- [Why they made that choice]

**GeeksforGeeks / TopCoder / HackerRank**:
- [How they handle this]

### What We're Doing Differently

[Explain how our approach differs and why]

**Differences**:
1. [Difference 1]: We do X, they do Y because [reason]
2. [Difference 2]: ...

**Similarities**:
1. [Similarity 1]: We both do X because [principle]
2. [Similarity 2]: ...

---

## Historical Context

### Evolution of This Problem

**Early Platforms (2000s)**: [How did they handle this?]
- Example: Project Euler did X

**Mid Platforms (2010s)**: [What changed?]
- Example: GeeksforGeeks introduced Y

**Modern Platforms (2020s)**: [Current state of the art]
- Example: NeetCode uses Z

**Our Decision (2025)**: [Where we fit in this evolution]

### Why Now?

[What recent developments or changes make this decision relevant now?]
- Technology maturity (e.g., "GitHub Actions became free in 2019")
- Community practices (e.g., "Markdown became standard for docs")
- Tool availability (e.g., "Prettier for formatting")

---

## Trade-offs

### Benefits

- ✅ **Benefit 1**: [Description]
  - Quantified: [e.g., "Reduces lines from 100 to 20"]
  - Impact: [e.g., "Easier to maintain"]

- ✅ **Benefit 2**: [Description]

- ✅ **Benefit 3**: [Description]

### Limitations

- ❌ **Limitation 1**: [Description]
  - Workaround: [How to mitigate]
  - Acceptable because: [Why we can live with this]

- ❌ **Limitation 2**: [Description]

- ❌ **Limitation 3**: [Description]

### Future Considerations

[What might make us revisit this decision?]
- If we reach X scale, consider Y
- If technology Z matures, reconsider
- If requirement W changes, reevaluate

---

## Implementation Plan

### Files to Create/Modify
- `path/to/file1.ext` - [What changes]
- `path/to/file2.ext` - [What changes]

### Steps
1. [Step 1]
2. [Step 2]
3. [Step 3]

### Testing Strategy
[How to verify this decision works]
- Test 1: [Description]
- Test 2: [Description]

### Rollback Plan
[If this doesn't work, how do we revert?]

---

## Learning Outcomes

After implementing this decision, you should understand:

1. **Concept 1**: [What you'll learn]
   - Why it matters: [Explanation]
   - Real-world application: [Example]

2. **Concept 2**: [What you'll learn]

3. **Concept 3**: [What you'll learn]

### Broader Principles

This decision teaches these software engineering principles:
- [Principle 1: e.g., "Separation of concerns"]
- [Principle 2: e.g., "Don't repeat yourself"]
- [Principle 3: e.g., "Convention over configuration"]

---

## References

### Code References
- **Our Code**: [Commit hash, file:line]
- **NeetCode**: `/home/user/leetcode/[path]:[lines]`
- **LeetCode**: [If available, link to their approach]

### Documentation
- [Relevant PEP / RFC / Standard]
- [Blog post or article]
- [Academic paper if applicable]

### Discussions
- [GitHub issue discussing this]
- [Forum thread]
- [Related StackOverflow question]

---

## Exercises

### Exercise 1: Understanding the Decision

**Task**: [Hands-on task to cement understanding]

**Difficulty**: ⭐⭐⭐☆☆
**Estimated Time**: XX minutes
**Learning Goal**: [What this teaches]

**Steps**:
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Expected Outcome**: [What success looks like]

**Hints**:
- [Hint 1]
- [Hint 2]

---

### Exercise 2: Extending the Decision

**Task**: [Challenge to go beyond the basic implementation]

**Difficulty**: ⭐⭐⭐⭐☆
**Estimated Time**: XX minutes
**Learning Goal**: [What this teaches]

---

### Exercise 3: Comparative Analysis

**Task**: Implement the rejected alternative and compare

**Difficulty**: ⭐⭐⭐⭐⭐
**Estimated Time**: XX hours
**Learning Goal**: Deeply understand the trade-offs

**Steps**:
1. Implement Alternative A
2. Benchmark performance (speed, memory, lines of code)
3. Compare maintainability
4. Write a summary of your findings

---

## Decision Validation

### Success Criteria

[How do we know this decision was correct?]
- ☑ Criterion 1: [Measurable outcome]
- ☑ Criterion 2: [Measurable outcome]

### Metrics to Track

- Metric 1: [e.g., "Time to add new problem"]
- Metric 2: [e.g., "Number of file naming errors"]
- Metric 3: [e.g., "Lines of code for automation"]

### Review Schedule

- **Short term** (1 week): [What to check]
- **Medium term** (1 month): [What to evaluate]
- **Long term** (6 months): [When to consider revision]

---

## Notes & Observations

[Free-form space for additional thoughts, edge cases, interesting discoveries]

### Edge Cases Discovered
- [Edge case 1]
- [Edge case 2]

### Interesting Observations
- [Observation 1]
- [Observation 2]

### Questions for Future
- [Question 1]
- [Question 2]

---

## Changelog

| Date | Change | Reason |
|------|--------|--------|
| YYYY-MM-DD | Initial version | ADR created |
| YYYY-MM-DD | Updated section X | [Reason for update] |

---

**Author**: [Your name]
**Reviewers**: [If applicable]
**Last Updated**: YYYY-MM-DD
**Status**: [Current status]
