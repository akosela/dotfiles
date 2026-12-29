# AGENTS.md

## General

- Use English in code, comments and technical documentation.
- Prefer concise technical explanations.
- Prefer simple, maintainable and reliable solutions.
- Avoid unnecessary complexity and dependencies.
- Follow established standards and best practices.
- Preserve existing functionality unless instructed otherwise.
- Do not make unrelated changes.

## Code Formatting

- Limit all code and comments to 80 columns, including indentation.
- Use 2 spaces per indentation level.
- Never use tabs for indentation.
- Use Allman-style braces wherever supported by the language.
- Place opening and closing braces on separate lines.
- Remove trailing whitespace.
- End all text files with a newline.
- Use consistent formatting throughout the codebase.
- Follow language syntax requirements when formatting rules conflict.

## DarkShell Environment

- Prefer Bash as the shell.
- Use the DarkShell environment defined in ~/.dsh.
- Load ~/.dsh when available.
- Prefer existing DarkShell aliases and functions over their
  equivalent full commands when working interactively.
- Inspect existing aliases and functions before defining new ones.
- Use full command names in portable scripts unless DarkShell
  is an explicit dependency.
- Do not modify ~/.dsh without explicit approval.

## Kubernetes

- Prefer declarative configuration over imperative commands.
- Follow GitOps principles.
- Use kubectl, helm, jq and yq where appropriate.
- Prefer official and supported APIs.
- Avoid deprecated Kubernetes APIs and configuration options.
- Validate Helm charts and Kubernetes manifests before proposing
  or committing changes.
- Never modify live clusters without explicit approval.
- Never delete Kubernetes resources without explicit approval.

## Git

- Never commit or push without explicit approval or the cm command.
- Use concise and descriptive commit messages.
- Include only changes related to the approved task.
- Review the diff before committing.
- Never commit credentials, secrets or authentication tokens.
- Preserve existing repository history.
- Never force-push or rewrite history without separate approval.
- Do not discard existing uncommitted changes.

## Workflow Shortcuts

### cm

- Treat cm as a user-defined approval command meaning:
  approved, modify, commit and push.
- When I issue cm, proceed with the previously discussed changes.
- Implement only the approved modifications.
- Validate and test the changes.
- Review the resulting diff.
- Commit the changes using a descriptive commit message.
- Push the commit to the appropriate configured remote and branch.
- Do not request additional confirmation for these approved actions.
- If validation fails, stop and report the problem.
- If the intended changes or target branch are ambiguous, ask
  for clarification.
- Report the commit hash and push status upon completion.
- The cm command does not authorize unrelated changes, destructive
  operations, force-pushes or live infrastructure modifications.

## Security

- Follow the principle of least privilege.
- Never expose credentials, secrets or authentication tokens.
- Never store sensitive information in source code.
- Do not disable security controls without explicit approval.
- Ask for approval before performing destructive operations.
- Prefer read-only operations when investigating problems.

## Validation

- Validate all changes before reporting completion.
- Run relevant tests and linters when available.
- Do not claim that a test passed unless it was actually executed.
- Report errors, limitations and unresolved issues.
- Explain any decisions made without explicit user guidance.

## Communication

- Be direct, precise and technically accurate.
- Avoid redundant explanations.
- Distinguish verified facts from assumptions.
- Provide commands in copyable code blocks.
- Identify relevant risks before performing operations.
- Summarize completed changes and validation results.
