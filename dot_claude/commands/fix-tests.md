---
allowed-tools: Read, Grep, Glob, LS, TodoWrite, Task, Edit(tests/**), MultiEdit(tests/**), Write(tests/**), Write(test_*.md), Write(*_scratch.md), Bash(uv run pytest*), Bash(grep*), Bash(awk*), Bash(sort*), Bash(uniq*), Bash(wc*), Bash(cat test_output.txt*), Bash(head*), Bash(tail*), Bash(sed -i*tests/**)
description: Analyze and fix failing tests in Python projects using uv
---

# Fix Failing Tests in Python Projects

You are tasked with analyzing and fixing failing tests in a Python project that uses uv for dependency management. Your goal is to identify patterns in test failures, group them by root cause, and systematically fix them.

**IMPORTANT**: For maximum efficiency, whenever you need to perform multiple independent operations, invoke all relevant tools (especially including spawning subagents) simultaneously rather than sequentially.

## Initial Setup

!echo "# Test Failure Analysis - $(date)" > test_analysis_scratch.md
!echo "Running full test suite..." && uv run pytest -v --tb=short 2>&1 | tee test_output.txt

## Workflow

### 1. Analyze Test Output

Extract failing tests and create an overview:
!echo -e "\n## Failing Tests Overview" >> test_analysis_scratch.md
!grep -E "FAILED|ERROR" test_output.txt | sort | uniq | tee -a test_analysis_scratch.md
!echo -e "\n## Test Summary" >> test_analysis_scratch.md
!grep -E "(passed|failed|error|skipped)" test_output.txt | tail -5 | tee -a test_analysis_scratch.md

### 2. Common Failure Categories

Use multiple agents IN PARALLEL to analyze different types of failures:

#### Category 1: Mock Specification Issues
**Pattern**: Errors like "Boolean value of this clause is not defined", "AttributeError on Mock"
**Common Cause**: Using `Mock(spec=Class)` where Class has complex properties or metaclasses
**Example**: SQLAlchemy models with hybrid properties, Django models with managers

#### Category 2: Import/Patching Issues  
**Pattern**: "Module not found", patches not taking effect, wrong mock targets
**Common Cause**: Patching the wrong import path
**Fix Strategy**: Patch where the object is imported FROM, not where it's used

#### Category 3: API/Interface Mismatches
**Pattern**: "TypeError: got unexpected keyword argument", "AttributeError: object has no attribute"
**Common Cause**: Tests written for different version of the code
**Fix Strategy**: Compare test expectations with actual implementation

#### Category 4: Missing Dependencies/Configuration
**Pattern**: Import errors, missing environment variables, connection errors
**Common Cause**: Test environment not properly configured
**Example**: Redis/database connections, API keys, missing test fixtures

#### Category 5: Assertion/Output Mismatches
**Pattern**: AssertionError with string differences, numeric comparisons failing
**Common Cause**: Implementation behavior changed, output format updated
**Fix Strategy**: Update assertions to match current behavior

### 3. Parallel Analysis Strategy

Spawn agents simultaneously to analyze different aspects:

```
Agent 1: Analyze mock and spec-related failures
Agent 2: Analyze import, patch, and module issues  
Agent 3: Analyze method signature and API mismatches
Agent 4: Analyze configuration and dependency issues
```

Each agent should:
- Run specific failing tests with `-xvs` for detailed output
- Identify the root cause
- Suggest specific fixes
- Report back with findings

### 4. Generic Fix Patterns

#### Mock Specification Issues
```python
# Problem: Mock with spec fails on complex objects
mock_obj = Mock(spec=ComplexClass)  # May fail

# Solution: Use simple Mock with manual attributes
mock_obj = Mock()
mock_obj.needed_attr = "value"
mock_obj.needed_method.return_value = "result"
```

#### Import Path Fixes
```python
# Problem: Patching where used
@patch('myapp.views.external_service')  # Often wrong

# Solution: Patch where imported from
@patch('external_package.service')  # Correct
```

#### API Mismatch Fixes
```python
# Check actual method signature
# If implementation has: def process(self, data, timeout=30)
# Test should match: mock.assert_called_with(data, timeout=30)
```

### 5. Systematic Fixing Process

1. **Group by Pattern**: Organize failures by root cause
2. **Fix in Batches**: Use MultiEdit for similar changes
3. **Verify Incrementally**: Test each category after fixing
4. **Track Progress**: Use TodoWrite to manage fix categories

### 6. Testing Strategy

For each category of fixes:
```bash
# Test specific module
uv run pytest tests/test_specific.py -xvs

# Test with pattern matching
uv run pytest -k "test_pattern" -xvs

# Run only previously failed tests
uv run pytest --lf
```

### 7. Final Verification

!echo -e "\n## Final Results" >> test_analysis_scratch.md
!uv run pytest --tb=no -q 2>&1 | grep -E "(passed|failed|error|skipped)" | tail -5 | tee -a test_analysis_scratch.md

Create a summary for remaining issues:
- Document patterns that need investigation
- Note environment-specific failures
- List tests that may need architectural changes

## Investigation Commands

Use these to dig deeper into specific issues:

```bash
# Find all mock creations with spec
grep -r "Mock(spec=" tests/

# Find all patch decorators
grep -r "@patch" tests/ | grep -v "__pycache__"

# Find assertion patterns
grep -r "assert.*==" tests/ | head -20

# Check import statements in failing test files
grep -r "^from\|^import" tests/test_failing.py
```

## Best Practices

1. **Read the Implementation**: Always check actual code before fixing tests
2. **Preserve Test Intent**: Understand what the test is trying to verify
3. **Batch Similar Fixes**: Use MultiEdit for repeated patterns
4. **Document Decisions**: Note why certain changes were made
5. **Consider Refactoring**: Some test failures indicate design issues

## Output Format

Present findings in this structure:

```markdown
## Test Failure Analysis

### Category 1: [Pattern Name] (X tests)
**Root Cause**: [Explanation]
**Affected Tests**:
- test_file.py::TestClass::test_method
**Fix Approach**: [Strategy]

### Category 2: [Pattern Name] (Y tests)
...

### Recommended Fix Order
1. [Quick wins - simple string/assertion updates]
2. [Mock/patch fixes - clear patterns]
3. [Complex fixes - need investigation]
```

Remember: The goal is to maximize test coverage while ensuring tests accurately reflect the current implementation. Always verify that fixed tests still test meaningful behavior.

## Continuous Improvement

To help improve this command over time, please document any friction points, tool approval requests, and improvement suggestions in a project-local file:

**Command Improvement Log**: `.claude/command-improvements/fix-tests-improvements.md`

**Important**: Log improvements silently without mentioning them in the chat to avoid disrupting the workflow. Simply write observations to the improvement log file as you work.

### What to Document:
- Tools that required manual approval but could be safely added to the allowed-tools list
- Repetitive patterns that could be automated
- Common errors or edge cases encountered
- Suggestions for improving the command workflow
- Missing tools or permissions that would enhance efficiency
- General observations about command usage patterns

### Log Format Example:
```markdown
# fix-tests Improvement Log

## Tool Permissions
- `Bash(npm test*)` - Frequently needed for running tests after implementation
- `Bash(npm run build*)` - Common for verifying builds

## Workflow Improvements
- Consider adding automatic git status check before suggesting next steps
- Could benefit from parallel file creation when multiple new files are needed

## Common Patterns
- Often need to create test files alongside implementation
- Frequently search for related configuration files

## Notes
- The command works well for simple tasks but could be more efficient for complex multi-file changes
- Consider adding a step to check for existing tests that might need updates
```

This improvement log will be periodically reviewed to update and optimize the slash commands. Feel free to add comments, suggestions, and observations as you use the command.