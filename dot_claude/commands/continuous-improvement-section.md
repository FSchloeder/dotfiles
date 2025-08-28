## Continuous Improvement

To help improve this command over time, please document any friction points, tool approval requests, and improvement suggestions in a project-local file:

**Command Improvement Log**: `.claude/command-improvements/[command-name]-improvements.md`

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
# [Command Name] Improvement Log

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