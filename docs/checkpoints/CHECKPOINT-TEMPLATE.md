# Phase X Checkpoint: [Phase Name]

**Prerequisites**: Completed commits X.1 through X.Y
**Estimated Time**: 2-3 hours
**Purpose**: Validate understanding before moving to next phase

---

## Overview

This checkpoint ensures you understand the concepts from Phase X before continuing. It includes:
- Self-assessment quiz
- Hands-on exercises
- Comparative analysis
- Performance benchmarking
- Reflection questions

**Passing Criteria**: Complete 80% of exercises, understand all quiz answers

---

## Part 1: Self-Assessment Quiz

### Conceptual Understanding

#### Question 1: [Concept]

**Q**: [Question text]

**Options**:
- A) [Option A]
- B) [Option B]
- C) [Option C]
- D) [Option D]

**Your Answer**: _____

**Correct Answer**: [Reveal after attempt]

**Explanation**: [Why this is correct, why others are wrong]

**Related ADR**: ADR-XXX

---

#### Question 2: [Concept]

[Same format as Question 1]

---

### Code Comprehension

#### Question 3: What does this code do?

```language
[Code snippet from the implementation]
```

**Q**: Explain what this code accomplishes and why it's designed this way.

**Your Explanation**:
[Write your answer here]

**Model Answer**:
[Detailed explanation]
- Purpose: [What it does]
- Design choice: [Why it's written this way]
- Alternatives: [What else could work]
- Trade-offs: [Why this approach was chosen]

---

#### Question 4: Debug the Code

```language
[Code with intentional bug]
```

**Q**: This code has a bug. Find it, explain what's wrong, and fix it.

**Bug Location**: Line _____

**What's Wrong**:
[Your explanation]

**Fix**:
```language
[Corrected code]
```

**Model Answer**:
- **Bug**: [Describe the bug]
- **Why it's wrong**: [Impact/behavior]
- **Fix**: [Corrected code]
- **Lesson**: [What this teaches about design]

---

### Design Questions

#### Question 5: Decision Justification

**Q**: Why did we choose [Design Decision X] over [Alternative Y]?

**Your Answer**:
[Write your reasoning]

**Model Answer**:
[Detailed justification with trade-offs]

**Reference**: ADR-XXX Section "Rationale"

---

## Part 2: Hands-On Exercises

### Exercise 1: [Exercise Name]

**Goal**: [What you'll accomplish]

**Difficulty**: ⭐⭐⭐☆☆
**Estimated Time**: 30-45 minutes
**Skills Practiced**:
- Skill 1
- Skill 2
- Skill 3

#### Task

[Detailed description of what to build/implement]

**Requirements**:
1. Requirement 1
2. Requirement 2
3. Requirement 3

**Starting Point**:
```language
// Provided starter code
```

**Expected Output**:
```
[What the result should look like]
```

#### Hints

<details>
<summary>Hint 1: General Approach</summary>

[High-level guidance]
</details>

<details>
<summary>Hint 2: Data Structure</summary>

[More specific hint]
</details>

<details>
<summary>Hint 3: Algorithm</summary>

[Near-solution hint]
</details>

#### Validation

Test your solution with these cases:

**Test 1**:
- Input: [Test input]
- Expected Output: [Expected result]
- Your Output: _____

**Test 2**:
[Additional test cases]

#### Solution

<details>
<summary>Click to reveal solution (try yourself first!)</summary>

```language
[Full solution code]
```

**Explanation**:
[How it works, why it's designed this way]

**Time Complexity**: O(...)
**Space Complexity**: O(...)

</details>

#### Reflection

After completing this exercise, answer:
1. What was the hardest part? Why?
2. What concept did this reinforce?
3. How would you explain this to someone else?

---

### Exercise 2: [Extension Challenge]

**Goal**: [More advanced task]

**Difficulty**: ⭐⭐⭐⭐☆
**Estimated Time**: 45-60 minutes

[Same structure as Exercise 1]

---

### Exercise 3: [Integration Task]

**Goal**: Combine concepts from multiple commits

**Difficulty**: ⭐⭐⭐⭐⭐
**Estimated Time**: 60+ minutes

[Same structure as Exercise 1]

---

## Part 3: Comparative Analysis

### Compare: Our Implementation vs NeetCode

| Aspect | Our Implementation | NeetCode | Why Different? |
|--------|-------------------|----------|----------------|
| [Aspect 1] | [Our approach] | [Their approach] | [Reason] |
| [Aspect 2] | [Our approach] | [Their approach] | [Reason] |
| Lines of code | ~XXX | ~YYY | [Explanation] |
| Languages supported | X | Y | [Explanation] |

### Compare: Our Implementation vs LeetCode

| Aspect | Our Implementation | LeetCode | Why Different? |
|--------|-------------------|----------|----------------|
| [Aspect 1] | [Our approach] | [Their approach] | [Reason] |

### Compare: Alternative Designs

**If we had chosen [Alternative Approach]**:

**Advantages**:
- ✅ [What would be better]

**Disadvantages**:
- ❌ [What would be worse]

**Verdict**: [Why we made the right choice / What we might reconsider]

---

## Part 4: Performance Benchmarking

### Benchmark 1: [What to measure]

**Setup**:
```bash
# Commands to run benchmark
```

**Metrics to Collect**:
- Metric 1: [e.g., "Time to parse JSON"]
- Metric 2: [e.g., "Memory usage"]
- Metric 3: [e.g., "Lines of code"]

**Your Results**:
- Metric 1: _____ [units]
- Metric 2: _____ [units]
- Metric 3: _____ [units]

**Expected Results** (from reference implementation):
- Metric 1: ~XXX [units]
- Metric 2: ~YYY [units]
- Metric 3: ~ZZZ [units]

**Analysis**:
- Is your implementation faster/slower? Why?
- Is it using more/less memory? Why?
- Is it more/less code? Why?

---

### Benchmark 2: Scalability Test

**Task**: Test with increasing problem counts (10, 50, 100, 500)

**Setup**:
```bash
# Script to generate test data
```

**Results Table**:

| Problems | Time (ms) | Memory (MB) | Notes |
|----------|-----------|-------------|-------|
| 10       | _____     | _____       |       |
| 50       | _____     | _____       |       |
| 100      | _____     | _____       |       |
| 500      | _____     | _____       |       |

**Analysis**:
- Is growth linear? Exponential? Why?
- At what scale does performance degrade?
- How does NeetCode (450 problems) perform?

---

## Part 5: Code Reading

### Read Real Implementation

**Task**: Read the equivalent code in NeetCode repository

**File**: `/home/user/leetcode/[path]`

**Questions to Answer**:

1. **Structure**: How is the code organized?
   - [Your observations]

2. **Differences**: What's different from our implementation?
   - [List differences]

3. **Improvements**: What could we learn from their approach?
   - [Insights gained]

4. **Trade-offs**: What trade-offs did they make?
   - [Analysis]

5. **Complexity**: Is their code more/less complex? Why?
   - [Comparison]

---

## Part 6: Deep Dive Questions

### Question 1: Architecture

**Q**: Explain the overall architecture of what we've built so far. Draw a diagram.

**Your Diagram**:
```
[ASCII diagram or description]
```

**Components**:
- Component 1: [Purpose]
- Component 2: [Purpose]

**Data Flow**:
1. [Step 1]
2. [Step 2]
3. [Step 3]

---

### Question 2: Design Principles

**Q**: What software engineering principles have we applied? Give examples from the code.

**Your Answer**:

**Principle 1**: [e.g., "Single Responsibility Principle"]
- **Example**: [Where in the code]
- **Why it matters**: [Benefit]

**Principle 2**: [e.g., "DRY - Don't Repeat Yourself"]
- **Example**: [Where in the code]
- **Why it matters**: [Benefit]

---

### Question 3: Future Extensions

**Q**: If you had to add [Feature X], how would you design it?

**Your Design**:

**Approach**: [High-level description]

**Files to Modify**:
- `file1.ext` - [Changes needed]
- `file2.ext` - [Changes needed]

**New Files to Create**:
- `file3.ext` - [Purpose]

**Challenges**:
- [Challenge 1]
- [Challenge 2]

**ADR**: [Would you write an ADR for this? What would it contain?]

---

## Part 7: Teaching Exercise

### Explain to Someone Else

**Task**: Pretend you're teaching this phase to a junior developer. Write a 5-minute explanation.

**Your Explanation**:
[Write your teaching explanation here]

**Should Cover**:
- ☑ What we built in this phase
- ☑ Why we made key decisions
- ☑ How the pieces fit together
- ☑ What to watch out for (common mistakes)
- ☑ Next steps

**Peer Review** (optional):
- Actually explain to a friend/colleague
- Ask them to implement based on your explanation
- Note what was clear vs confusing

---

## Part 8: Reflection & Meta-Learning

### What Did You Learn?

**Technical Skills**:
- [Skill 1]
- [Skill 2]
- [Skill 3]

**Conceptual Understanding**:
- [Concept 1]
- [Concept 2]

**Design Thinking**:
- [Insight 1]
- [Insight 2]

---

### What Was Challenging?

**Challenge 1**: [Description]
- **Why it was hard**: [Explanation]
- **How you overcame it**: [Your approach]
- **What you learned**: [Lesson]

**Challenge 2**: [Description]

---

### What Would You Do Differently?

**If starting this phase again**:
- I would [change/improve X] because [reason]
- I would spend more/less time on [Y] because [reason]

---

### How Does This Connect to Other Knowledge?

**Connections to**:
- **Algorithms course**: [How this relates]
- **System design**: [How this relates]
- **Real job experience**: [How this relates]
- **Other projects**: [How this relates]

---

## Part 9: Next Steps Preparation

### Before Moving to Phase X+1

**Prerequisites Check**:
- ☑ Completed all commits in Phase X
- ☑ Passed 80% of quiz questions
- ☑ Completed at least 2/3 exercises
- ☑ Read the next phase's ADRs
- ☑ Understand the architecture so far

### Preview Phase X+1

**What's Coming**:
- [Overview of next phase]
- [New concepts to learn]
- [How it builds on this phase]

**Recommended Preparation**:
- [ ] Read: [Resource 1]
- [ ] Review: [Concept from earlier]
- [ ] Practice: [Related skill]

---

## Checkpoint Completion

### Self-Grade

**Quiz**: _____ / 5 (80% needed)
**Exercises**: _____ / 3 (2/3 needed)
**Code Reading**: ☑ / ☐ (Required)
**Reflection**: ☑ / ☐ (Required)

**Overall**: PASS / REVIEW NEEDED / NOT READY

### If You Didn't Pass

**Action Items**:
1. Review ADRs: [Which ones]
2. Re-do exercises: [Which ones]
3. Ask for help: [Where to get it]
4. Take a break and retry tomorrow

### If You Passed

**Congratulations!** You're ready for Phase X+1.

**Document Your Journey**:
- Commit your checkpoint answers
- Write a blog post about what you learned
- Share your implementation on GitHub
- Help someone else with this phase

---

## Resources

### Relevant ADRs
- ADR-XXX: [Title]
- ADR-YYY: [Title]

### Code References
- `/home/user/leetcode/[path]`
- Your implementation: `[path]`

### Additional Reading
- [Article 1]
- [Blog post 2]
- [Documentation 3]

### Where to Get Help
- GitHub Discussions: [Link]
- Discord/Slack: [Link]
- StackOverflow: [Tag]

---

**Checkpoint Version**: 1.0
**Last Updated**: YYYY-MM-DD
**Estimated Completion Time**: 2-3 hours
**Difficulty**: ⭐⭐⭐☆☆
