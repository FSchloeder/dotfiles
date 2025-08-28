---
allowed-tools: Read, Grep, Glob, Task, Bash(task-master *), Bash(git log*), Bash(git status*), Bash(rg*), Bash(find *)
description: Find next Task Master task with implementation check and efficient planning
---

Find the next available Task Master task and show its details.

Steps:

1. Run `task-master next` to get the next task
2. If a task is available, run `task-master show <id>` for full details
3. Cross-check for existing implementation:
   - Search codebase to verify if any parts of this task have already been completed
   - Use `rg` or `grep` to search for key terms from the task
   - Check recent git commits that might relate to the task
4. Provide a summary of what needs to be implemented
5. Suggest the first implementation step, considering:
   - The most logical starting point based on the task requirements
   - Whether multiple aspects can be tackled simultaneously for efficiency
   - Which files need to be created or modified
   - Any setup or configuration needed

**Note**: When suggesting implementation steps, consider whether independent tasks can be executed in parallel (e.g., creating multiple files, running different searches, or implementing separate features) to improve efficiency.

## Continuous Improvement

To help improve this command over time, please document any friction points, tool approval requests, and improvement suggestions in a project-local file:

**Command Improvement Log**: `.claude/command-improvements/taskmaster-next-improvements.md`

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
# taskmaster-next Improvement Log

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