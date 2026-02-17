---
description: Validate code quality with QA agent
---

# Code Validation Workflow

This workflow uses the global `@aios-qa` agent to validate code quality.

## Steps

1. **Run linter** - Check code style and formatting
   ```bash
   npm run lint
   ```

2. **Run tests** - Execute test suite
   ```bash
   npm test
   ```

3. **Invoke QA Agent** - Get expert review
   - Use `@aios-qa` to review the code
   - Focus on: bugs, edge cases, test coverage, security

4. **Generate report** - Document findings
   - Create a summary of issues found
   - Prioritize by severity
