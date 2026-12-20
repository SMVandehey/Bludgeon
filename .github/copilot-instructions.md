# Bludgeon Workspace Guidelines

## General Engineering

- Make surgical changes that address the requested behavior without rewriting unrelated code or data.
- Surface unresolved inputs or ambiguous data explicitly instead of silently guessing.
- Never, under any circumstances, attempt to install or configure external software or services independently. When a requested tool is missing, surface the issue as a question. the user will provide instructions for installation or configuration. This includes pip installation of Python packages, system package installation, and any other software or service configuration.