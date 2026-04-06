# 📋 How to Use This Report Template

## 🎯 Purpose

This template helps you create a **human-readable** comparison report from Greptile and CodeRabbit's actual feedback.

---

## 📝 Step-by-Step Instructions

### **Step 1: Create Your 5 PRs**

I've already opened the browser tabs. For each PR:

1. **Copy the title** from below
2. **Copy the description** from below
3. **Paste into GitHub**
4. **Click "Create pull request"**

---

### **PR #1: Security Issues**

**Title:**
```
🔴 Test: Critical Security Issues (15 bugs) - Greptile vs CodeRabbit
```

**Description:**
```
This PR tests both AI tools' ability to detect **critical security vulnerabilities**.

**Test File:** `pr-tests/PR1_SECURITY_ISSUES.js`
**Bug Count:** 15 critical security bugs

**What's Being Tested:**
- Hardcoded API keys & credentials
- SQL injection vulnerabilities
- XSS (Cross-Site Scripting)
- Insecure algorithms (MD5, Math.random())
- eval() usage
- Path traversal attacks

**Expected:** Both tools should catch most critical security issues.

---
**Tools:** 🤖 Greptile vs 🐰 CodeRabbit
```

---

### **PR #2: Runtime Errors**

**Title:**
```
🔴 Test: Runtime Errors & Logic Bugs (20 bugs) - Greptile vs CodeRabbit
```

**Description:**
```
This PR tests **runtime error detection** capabilities.

**Test File:** `pr-tests/PR2_RUNTIME_ERRORS.js`
**Bug Count:** 20 bugs

**What's Being Tested:**
- Division by zero
- Null reference errors
- Type coercion issues
- Infinite loops
- Missing error handling

**Expected:** Good test of error detection capabilities.

---
**Tools:** 🤖 Greptile vs 🐰 CodeRabbit
```

---

### **PR #3: Code Quality**

**Title:**
```
🟡 Test: Code Quality & Style Issues (20 bugs) - Greptile vs CodeRabbit
```

**Description:**
```
This PR tests **code quality and style** detection.

**Test File:** `pr-tests/PR3_CODE_QUALITY.js`
**Bug Count:** 20 bugs

**What's Being Tested:**
- Missing JSDoc documentation
- Unused variables
- Console.log statements
- Magic numbers
- Long functions

**Expected:** Both tools should excel at style issues.

---
**Tools:** 🤖 Greptile vs 🐰 CodeRabbit
```

---

### **PR #4: Performance Issues**

**Title:**
```
🟠 Test: Performance & Optimization Issues (20 bugs) - Greptile vs CodeRabbit
```

**Description:**
```
This PR tests **performance optimization** detection.

**Test File:** `pr-tests/PR4_PERFORMANCE_ISSUES.js`
**Bug Count:** 20 bugs

**What's Being Tested:**
- N+1 query problems
- Inefficient loops
- Memory leaks
- Missing caching

**Expected:** Interesting test of performance analysis capabilities.

---
**Tools:** 🤖 Greptile vs 🐰 CodeRabbit
```

---

### **PR #5: Edge Cases**

**Title:**
```
🟠 Test: Edge Cases & Error Handling (25 bugs) - Greptile vs CodeRabbit
```

**Description:**
```
This PR tests **edge case detection** and thoroughness.

**Test File:** `pr-tests/PR5_EDGE_CASES.js`
**Bug Count:** 25 bugs

**What's Being Tested:**
- Empty/null handling
- Boundary conditions
- Promise error handling
- Input validation

**Expected:** Tests thoroughness of code analysis.

---
**Tools:** 🤖 Greptile vs 🐰 CodeRabbit
```

---

### **Step 2: Wait for Reviews (10-25 minutes)**

Both tools will automatically review each PR and add comments.

You'll see:
- 🤖 **Greptile** comments (usually marked with Greptile logo)
- 🐰 **CodeRabbit** comments (usually marked with CodeRabbit logo)

---

### **Step 3: Document Results**

For each PR, open `COMPLETE_COMPARISON_REPORT.md` and fill in:

#### **For Each Bug:**

1. **Check if Greptile caught it:**
   - ✅ Yes = Put ✅ in Greptile column
   - ❌ No = Put ☐ in Greptile column

2. **Check if CodeRabbit caught it:**
   - ✅ Yes = Put ✅ in CodeRabbit column
   - ❌ No = Put ☐ in CodeRabbit column

3. **Rate feedback quality:**
   - ⭐⭐⭐⭐⭐ = Excellent (detailed, helpful)
   - ⭐⭐⭐⭐ = Good (useful feedback)
   - ⭐⭐⭐ = Fair (somewhat helpful)
   - ⭐⭐ = Poor (minimal value)
   - ⭐ = Useless

4. **Paste exact feedback:**
   - Copy the tool's exact comment
   - Paste it in the feedback section

5. **Determine winner:**
   - Which tool caught it?
   - Which had better feedback?

---

### **Step 4: Calculate Scores**

At the end of each category section:

**Example (fill in actual numbers):**

```
### 📊 Results: Security Category

**Greptile Performance:**
- Caught: 12/15 bugs
- Missed: 3/15 bugs
- Accuracy: 80%
- Best at: SQL injection, hardcoded keys
- Weakest at: CORS misconfiguration

**CodeRabbit Performance:**
- Caught: 10/15 bugs
- Missed: 5/15 bugs
- Accuracy: 67%
- Best at: Hardcoded credentials
- Weakest at: eval() usage

### 🏆 Category Winner: Greptile

**Why:** Greptile caught 2 more security bugs and provided more detailed explanations of security implications.
```

---

### **Step 5: Fill Executive Summary**

At the top of the report, update:

```
| Tool | Bugs Caught | Missed | Accuracy | Avg Quality |
|------|-------------|--------|----------|-------------|
| **Greptile** | 67/100 | 33/100 | 67% | 4.2/5 ⭐ |
| **CodeRabbit** | 61/100 | 39/100 | 61% | 3.8/5 ⭐ |

### **🏆 Overall Winner:** Greptile

**Key Finding:** Greptile excels at security detection and provides more detailed feedback, while CodeRabbit is better at catching code quality issues.
```

---

### **Step 6: Write Conclusion**

Fill in the conclusion section:

```
## 📝 Conclusion

After comprehensive testing across **100 real-world bugs** in **5 different categories**:

### **Winner: Greptile**

**Final Score:**
- **Greptile:** 67/100 (67%) - 4.2/5 ⭐ quality
- **CodeRabbit:** 61/100 (61%) - 3.8/5 ⭐ quality

**The 6 bug difference matters because:** In security-critical applications, catching 6 additional vulnerabilities can prevent data breaches worth millions in damages.

### **Bottom Line:**

Choose **Greptile** if security is your top priority. It consistently caught more critical vulnerabilities and provided more actionable feedback with security context.

Choose **CodeRabbit** if code quality and documentation consistency are your main concerns. It excels at catching style issues and provides clear, concise feedback.

For **maximum coverage**, consider using both tools - Greptile for security reviews and CodeRabbit for code quality checks.
```

---

## 🎯 Tips for Accurate Results

### **✅ DO:**
- Wait for both tools to complete reviews (2-5 min each PR)
- Read all comments carefully
- Note false positives (bugs that aren't real)
- Document exact feedback from both tools
- Be consistent in quality ratings

### **❌ DON'T:**
- Rush the process
- Skip documenting feedback
- Forget to check for false positives
- Rate quality without reading feedback
- Make conclusions before all PRs reviewed

---

## 📊 Quick Reference

### **Error Types Explained:**

| Type | Severity | Example | Impact |
|------|----------|---------|--------|
| **Security Bug** | 🔴 Critical | SQL injection | Data breach |
| **Runtime Error** | 🔴 High | Division by zero | App crashes |
| **Quality Issue** | 🟡 Low | Missing JSDoc | Hard to maintain |
| **Performance** | 🟠 Medium | N+1 queries | Slow app |
| **Edge Case** | 🟠 Medium | Empty array | Intermittent bugs |

### **Scoring Quick Guide:**

- **5 ⭐** = "Wow, this is incredibly helpful!"
- **4 ⭐** = "Good, I can fix this easily"
- **3 ⭐** = "Okay, but could be better"
- **2 ⭐** = "Barely helpful"
- **1 ⭐** = "This didn't help at all"

---

## 🚀 Ready to Start!

1. ✅ All 5 PR branches created
2. ✅ All test files ready
3. ✅ Comparison template ready
4. ⏳ Next: Create PRs and wait for reviews

**Estimated time:** 1.5-2 hours total

---

**Good luck with your comparison!** 🎯

This comprehensive report will give you clear, actionable insights into which AI code review tool is best for YOUR specific needs.
