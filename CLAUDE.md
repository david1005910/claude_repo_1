# CLAUDE.md - AI Assistant Guide for claude_repo_1

**Last Updated**: 2025-12-01
**Repository**: claude_repo_1
**Purpose**: Claude repository test

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Current Repository State](#current-repository-state)
3. [Project Structure](#project-structure)
4. [Development Workflow](#development-workflow)
5. [Git Conventions](#git-conventions)
6. [Code Style and Conventions](#code-style-and-conventions)
7. [Testing Strategy](#testing-strategy)
8. [AI Assistant Guidelines](#ai-assistant-guidelines)
9. [Common Tasks](#common-tasks)

---

## Repository Overview

This is a test repository for Claude AI assistant integration and workflow testing.

### Key Information
- **Repository Name**: claude_repo_1
- **Current Status**: Initial setup/minimal repository
- **Primary Purpose**: Testing Claude AI assistant capabilities and workflows
- **Branch Strategy**: Feature branches with `claude/` prefix

---

## Current Repository State

### Existing Files
```
claude_repo_1/
├── .git/              # Git version control
├── README.md          # Basic repository description
└── CLAUDE.md          # This file - AI assistant guide
```

### Repository Characteristics
- Initialized git repository
- Minimal file structure (starter state)
- Ready for expansion and development
- No specific technology stack currently implemented

---

## Project Structure

### Current Structure
The repository is currently in its initial state with minimal files.

### Recommended Future Structure
As the repository grows, consider organizing it as follows:

```
claude_repo_1/
├── .git/              # Version control
├── .gitignore         # Git ignore patterns
├── README.md          # Project documentation
├── CLAUDE.md          # This file
├── src/               # Source code
│   ├── components/    # Reusable components
│   ├── utils/         # Utility functions
│   └── main.*         # Main entry point
├── tests/             # Test files
├── docs/              # Documentation
├── config/            # Configuration files
└── scripts/           # Build/deployment scripts
```

**Note**: The actual structure should be determined based on the technology stack chosen for the project.

---

## Development Workflow

### Branch Strategy

#### Branch Naming Convention
- **Feature branches**: `claude/claude-md-{session-id}-{unique-id}`
- **Main branch**: Default branch for stable code
- **Current working branch**: `claude/claude-md-mimok1hcejbzhq5u-014q1UKXFnGUizxKE7LywKAX`

#### Workflow Steps
1. **Start**: Ensure you're on the correct feature branch
2. **Develop**: Make changes following conventions
3. **Commit**: Use clear, descriptive commit messages
4. **Push**: Push to the designated branch using `git push -u origin <branch-name>`
5. **Review**: Create pull requests for code review

### Git Operations Best Practices

#### Push Operations
```bash
# Always use -u flag for new branches
git push -u origin <branch-name>

# Branch name MUST start with 'claude/' and end with matching session ID
# Otherwise push will fail with 403 HTTP error
```

#### Retry Logic for Network Issues
- Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
- Applies to: push, fetch, pull operations

#### Fetch/Pull Operations
```bash
# Prefer fetching specific branches
git fetch origin <branch-name>

# For pulls
git pull origin <branch-name>
```

---

## Git Conventions

### Commit Message Format

Follow these conventions for clear commit history:

```
<type>: <short description>

<optional detailed description>

<optional footer>
```

#### Commit Types
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `style`: Code style changes (formatting, etc.)
- `perf`: Performance improvements

#### Examples
```bash
# Good commit messages
git commit -m "feat: add user authentication module"
git commit -m "fix: resolve null pointer in data parser"
git commit -m "docs: update README with installation instructions"

# Avoid vague messages
git commit -m "update"  # ❌ Too vague
git commit -m "fix stuff"  # ❌ Not descriptive
```

### Git Safety Rules

**NEVER:**
- Update git config without explicit permission
- Run destructive commands (force push, hard reset) without user approval
- Skip hooks (--no-verify, --no-gpg-sign) unless requested
- Force push to main/master branch
- Commit files with secrets (.env, credentials.json, etc.)

**ALWAYS:**
- Check authorship before amending commits
- Verify branch status before pushing
- Use meaningful commit messages
- Review changes before committing

---

## Code Style and Conventions

### General Principles

1. **Keep It Simple**: Avoid over-engineering solutions
2. **Make Minimal Changes**: Only change what's necessary for the task
3. **No Premature Abstractions**: Don't create helpers for one-time operations
4. **Delete Unused Code**: Remove it completely, no commented-out code
5. **Validate at Boundaries**: Only validate user input and external APIs

### Code Quality Guidelines

#### What to AVOID
- ❌ Adding features not explicitly requested
- ❌ Refactoring code not directly related to the task
- ❌ Adding comments/docstrings to unchanged code
- ❌ Creating abstractions for single use cases
- ❌ Adding error handling for impossible scenarios
- ❌ Backwards-compatibility hacks (renaming `_vars`, re-exporting types)

#### What to DO
- ✅ Read existing code before making changes
- ✅ Make focused, minimal changes
- ✅ Follow existing patterns in the codebase
- ✅ Write clear, self-documenting code
- ✅ Add comments only where logic isn't self-evident
- ✅ Delete unused code completely

### Security Considerations

Always check for and avoid:
- Command injection vulnerabilities
- XSS (Cross-Site Scripting)
- SQL injection
- OWASP Top 10 vulnerabilities
- Hardcoded credentials or secrets
- Insecure cryptographic practices

---

## Testing Strategy

### Testing Approach (To Be Defined)

As the project grows, establish:
- Unit testing framework
- Integration testing approach
- Test coverage requirements
- CI/CD pipeline for automated testing

### Current State
- No tests currently implemented
- Testing framework to be determined based on chosen technology stack

---

## AI Assistant Guidelines

### Before Making Changes

1. **Read First**: Always read files before modifying them
2. **Understand Context**: Review related code and dependencies
3. **Plan Complex Tasks**: Use TodoWrite tool for multi-step tasks
4. **Ask When Unclear**: Don't assume requirements

### During Development

1. **Use Specialized Tools**: Prefer Read/Edit/Write over bash commands for file operations
2. **Parallel Operations**: Make independent tool calls in parallel when possible
3. **Track Progress**: Update todos as you work (mark in_progress → completed)
4. **Commit Appropriately**: Only commit when explicitly requested

### Code References

When referencing code, use the format: `file_path:line_number`

Example: "The initialization happens in `src/main.js:42`"

### Task Management

**Use TodoWrite for:**
- Tasks with 3+ steps
- Complex, non-trivial tasks
- User-provided task lists
- Multi-file modifications

**Don't use TodoWrite for:**
- Single, straightforward tasks
- Trivial operations
- Purely informational requests

### Communication Style

- Keep responses concise and technical
- Use GitHub-flavored markdown
- No emojis unless explicitly requested
- Focus on facts over validation
- Be direct and objective

---

## Common Tasks

### Setting Up the Repository

```bash
# Clone the repository
git clone <repository-url>
cd claude_repo_1

# Check current branch
git branch

# Fetch latest changes
git fetch origin
```

### Creating a New Feature

```bash
# Ensure you're on the correct branch
git checkout claude/claude-md-mimok1hcejbzhq5u-014q1UKXFnGUizxKE7LywKAX

# Make your changes
# ... edit files ...

# Stage changes
git add <files>

# Commit with descriptive message
git commit -m "feat: description of feature"

# Push to remote
git push -u origin claude/claude-md-mimok1hcejbzhq5u-014q1UKXFnGUizxKE7LywKAX
```

### Checking Repository Status

```bash
# View current status
git status

# View recent commits
git log --oneline -10

# View changes
git diff

# View staged changes
git diff --cached
```

---

## Future Considerations

As this repository evolves, update this document to include:

1. **Technology Stack Details**
   - Programming language(s)
   - Frameworks and libraries
   - Build tools and package managers
   - Development dependencies

2. **Project-Specific Conventions**
   - Naming conventions for files and variables
   - Module organization patterns
   - API design patterns
   - Database schema conventions (if applicable)

3. **Development Environment**
   - Required software versions
   - Environment setup instructions
   - IDE/editor recommendations
   - Debugging procedures

4. **Deployment Process**
   - Build procedures
   - Deployment targets
   - Environment configurations
   - Release procedures

5. **Dependencies Management**
   - How to add new dependencies
   - Update procedures
   - Security considerations

---

## Questions or Issues?

For issues or questions about this repository:
- Check git commit history for context: `git log`
- Review recent changes: `git diff`
- Consult with the repository owner or team members

---

**Note**: This document should be updated regularly as the repository evolves and new conventions are established.
