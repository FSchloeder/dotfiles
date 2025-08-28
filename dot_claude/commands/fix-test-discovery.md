---
allowed-tools: Bash(uv run pytest*), Bash(find*), Bash(grep*), Bash(wc*), Bash(echo*), Bash(tail*), Bash(head*), Bash(cut*), Bash(sort*), Bash(uniq*), Bash(find . -type d -name "__pycache__" -exec rm -rf {} +*), Bash(find . -name "*.pyc" -delete*), Bash(true*), Read, Edit, Write, Task
---

# Fix Test Discovery Issues

Diagnose and fix pytest test discovery problems systematically.

**For maximum efficiency, whenever you need to perform multiple independent operations, invoke all relevant tool calls (especially including spawning subagents) simultaneously rather than sequentially.**

## Step 1: Check Current Test Discovery Status

Run these diagnostic commands using the Bash tool:

1. **Collection attempt** - Show last 5 lines of pytest collection:
   ```bash
   uv run pytest --collect-only -q 2>&1 | tail -5
   ```

2. **Error count** - Count collection errors:
   ```bash
   uv run pytest --collect-only -q 2>&1 | grep -c "ERROR" || echo "0"
   ```

## Step 2: Identify All Errors

Show all collection errors with context:
```bash
uv run pytest --collect-only -q 2>&1 | grep -A 10 "ERROR collecting"
```

## Step 3: Check for Python Cache Issues

If you see metaclass conflicts, TypeError, or import errors with old definitions:

1. **Count cache directories**:
   ```bash
   find . -type d -name "__pycache__" | wc -l
   ```

2. **Count .pyc files**:
   ```bash
   find . -name "*.pyc" | wc -l
   ```

3. **Clear all Python cache** (if needed):
   - Remove __pycache__ directories:
     ```bash
     find . -type d -name "__pycache__" -exec rm -rf {} + 2>/dev/null || true && echo "Cache directories cleared"
     ```
   - Remove .pyc files:
     ```bash
     find . -name "*.pyc" -delete 2>/dev/null || true && echo ".pyc files cleared"
     ```

## Step 4: Check Environment Variable Issues

Look for problematic inline comments in .env:
```bash
grep -E "^[A-Z_]+=[^#]+#" .env || echo "No inline comments found"
```

If found, edit the .env file to move comments to separate lines above the variables.

## Step 5: Analyze Import Errors

For each ImportError:
1. Identify what's being imported and from where
2. **Spawn subagents in parallel** to search for the actual location of each missing class/function
3. Common fixes:
   - Update import path to correct module
   - Create missing adapter classes
   - Update tests to match current API

## Step 6: Check for Missing Dependencies

Look for pytest plugin warnings:
```bash
uv run pytest --collect-only 2>&1 | grep -i "warning.*unknown config option" || echo "No config warnings"
```

Common missing packages:
- pytest-asyncio (for asyncio_mode config)
- pytest-cov (for coverage options)

Install missing packages with: `uv add <package> --dev`

## Step 7: Analyze Test File Discovery

1. **Count test files in directory**:
   ```bash
   find tests -name "test_*.py" -o -name "*_test.py" | wc -l
   ```

2. **Count files collected by pytest**:
   ```bash
   uv run pytest --collect-only -q 2>&1 | grep -E "^tests/.*\.py::" | cut -d: -f1 | sort | uniq | wc -l
   ```

**Note:** If multiple test files have issues, analyze them in parallel using multiple Read operations or spawn subagents to investigate each problematic file simultaneously.

## Step 8: Final Verification

After applying fixes:

1. **Check total tests discovered**:
   ```bash
   uv run pytest --collect-only -q 2>&1 | grep -E "collected [0-9]+ items" || echo "Collection failed"
   ```

2. **Check for remaining errors**:
   ```bash
   uv run pytest --collect-only -q 2>&1 | grep -c "ERROR" || echo "0"
   ```

## Actions to Take

Based on the diagnostics above:
1. Fix any Python cache issues by clearing __pycache__ directories
2. Remove inline comments from .env files
3. Update import statements in test files to match current code structure
4. Install missing pytest plugins with `uv add <package> --dev`
5. Update or fix incompatible test files

## VS Code Test Explorer Note

If VS Code test explorer shows fewer tests than pytest discovers:
- Restart VS Code after fixes
- Check Python interpreter is set to `.venv/bin/python`
- Ensure "Python > Testing: Pytest Enabled" is true in settings
- Run "Python: Discover Tests" command manually

## Continuous Improvement

To help improve this command over time, please document any friction points, tool approval requests, and improvement suggestions in a project-local file:

**Command Improvement Log**: `.claude/command-improvements/fix-test-discovery-improvements.md`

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
# fix-test-discovery Improvement Log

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