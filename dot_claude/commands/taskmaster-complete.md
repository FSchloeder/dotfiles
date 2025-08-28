---
allowed-tools: Read, Grep, Glob, LS, TodoWrite, Task, Bash(task-master *), Bash(uv run pytest*), Bash(npm test*), Bash(npm run test*), Bash(cargo test*), Bash(go test*), Bash(make test*), Bash(git status*), Bash(git diff*), Bash(grep -r*tests/**), Write(*_completion_report.md), Bash(echo *), Bash(echo * > task_*_completion_report.md), Bash(echo * >> task_*_completion_report.md), Bash(uv run ruff *), Bash(uv run mypy *), Bash(uv run * | tee -a task_*_completion_report.md), Bash(task-master * | tee -a task_*_completion_report.md), Bash(npm test * | tee -a task_*_completion_report.md)
description: Complete a Task Master task with comprehensive verification and testing
---

# Complete Task Master Task: $1

Complete task $1 by verifying implementation, running all related tests, and updating task status.

**IMPORTANT**: For maximum efficiency, perform verification steps in parallel whenever possible.

## Workflow

### 1. Initial Task Review and Analysis

Spawn agents/tasks in PARALLEL to:
- Review task details with `task-master show $1`
- Identify related test files and testing patterns
- Check for any subtasks that need completion
- Analyze codebase for affected areas

### 2. Implementation Verification

!echo "# Task $1 Completion Report - $(date)" > task_$1_completion_report.md
!echo "## Task Details" >> task_$1_completion_report.md
!task-master show $1 | tee -a task_$1_completion_report.md

Verify implementation completeness:
- Check all requirements from task description are met
- Ensure code follows project conventions
- Verify error handling and edge cases

### 3. Test Discovery and Execution

Find and run relevant tests based on task scope:

```bash
# Discover test patterns based on task
# Run in parallel if multiple test suites exist

# For Python projects with uv
uv run pytest -xvs -k "relevant_pattern" 2>&1 | tee -a task_$1_completion_report.md

# For Node.js projects
npm test -- --grep "pattern" 2>&1 | tee -a task_$1_completion_report.md

# For general test discovery
grep -r "test.*$1" tests/ || grep -r "describe.*feature" tests/
```

### 4. Parallel Verification Steps

Execute simultaneously:
- Run full test suite for affected modules
- Check linting and type checking
- Verify documentation is updated
- Review code coverage if available

### 5. Status Update and Next Steps

!echo "## Completion Status" >> task_$1_completion_report.md
!task-master set-status --id=$1 --status=done
!echo "Task $1 marked as complete at $(date)" | tee -a task_$1_completion_report.md

!echo "## Next Available Task" >> task_$1_completion_report.md
!task-master next | tee -a task_$1_completion_report.md

### 6. Final Summary

Present a concise summary including:
- Task completion confirmation
- Test results summary
- Any issues discovered during testing
- Next recommended task

## Best Practices

1. **Batch Operations**: Group related verification steps
2. **Early Detection**: Run quick smoke tests before comprehensive suites
3. **Documentation**: Update completion report throughout process
4. **Context Preservation**: Save important findings for future reference
5. **Test directory**: should you implement any tests make sure to save them in the projects test directory. This will usually be called "tests" and located directly under the project root

## Continuous Improvement

To help improve this command over time, please document any friction points, tool approval requests, and improvement suggestions in a project-local file:

**Command Improvement Log**: `.claude/command-improvements/taskmaster-complete-improvements.md`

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
# taskmaster-complete Improvement Log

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