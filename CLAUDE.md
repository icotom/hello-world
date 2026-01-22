# CLAUDE.md - AI Assistant Guide for hello-world Repository

**Last Updated:** 2026-01-22
**Repository:** icotom/hello-world
**Purpose:** Minimal starter repository template

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Current Structure](#current-structure)
3. [Git Workflow & Branch Conventions](#git-workflow--branch-conventions)
4. [Development Guidelines](#development-guidelines)
5. [File Handling Conventions](#file-handling-conventions)
6. [AI Assistant Instructions](#ai-assistant-instructions)
7. [Adding New Projects](#adding-new-projects)

---

## Repository Overview

This is a **minimal starter repository** initialized in 2017, currently containing only Git configuration files. It serves as a clean foundation for new projects with proper cross-platform file handling conventions pre-configured.

### Key Characteristics

- **Type:** Empty template/starter repository
- **Primary Language:** Not yet defined (configured for C# support)
- **Status:** Ready for development - no existing codebase
- **Initial Commit:** 79aa9fb ":tada: Added .gitattributes" (Feb 9, 2017)

---

## Current Structure

```
hello-world/
├── .git/                    # Git repository metadata
├── .gitattributes          # Git file handling configuration
└── CLAUDE.md              # This file (AI assistant guide)
```

### Files Present

- **`.gitattributes`** - Configures line ending normalization and diff drivers
- **`CLAUDE.md`** - Documentation for AI assistants (this file)

### Files Notably Absent

- No source code files
- No README.md (should be created when project direction is established)
- No .gitignore (should be added based on chosen technology stack)
- No package/dependency management files
- No build or CI/CD configuration
- No LICENSE file

---

## Git Workflow & Branch Conventions

### Branch Structure

**Current Branch:** `claude/claude-md-mkp9p2b5fgg42i4w-urX3J`

### Branching Strategy

1. **Feature Branches:** Use descriptive names
   - Format: `feature/<description>` or `claude/<session-id>`
   - AI-created branches MUST follow: `claude/claude-*-<session-id>`

2. **Branch Operations:**
   ```bash
   # Always push with upstream tracking
   git push -u origin <branch-name>

   # Fetch specific branches
   git fetch origin <branch-name>

   # Pull with explicit branch
   git pull origin <branch-name>
   ```

3. **Network Retry Policy:**
   - If push/fetch/pull fails due to network errors, retry up to 4 times
   - Use exponential backoff: 2s, 4s, 8s, 16s

### Commit Guidelines

1. **Commit Message Format:**
   ```
   <type>: <short description>

   <optional detailed description>
   ```

2. **Commit Types:**
   - `feat:` - New feature
   - `fix:` - Bug fix
   - `docs:` - Documentation changes
   - `refactor:` - Code refactoring
   - `test:` - Adding tests
   - `chore:` - Maintenance tasks

3. **Best Practices:**
   - Write clear, descriptive commit messages
   - Focus on the "why" rather than "what"
   - Keep commits atomic and focused
   - Never commit secrets or credentials

### Pull Request Workflow

When creating PRs:

1. Ensure branch is up to date with target branch
2. Review all changes with `git diff <base-branch>...HEAD`
3. Create PR with format:
   ```markdown
   ## Summary
   - [Bullet point 1]
   - [Bullet point 2]

   ## Test Plan
   - [ ] Test item 1
   - [ ] Test item 2
   ```

---

## Development Guidelines

### General Principles

1. **Minimalism:** Only add what's necessary
2. **No Over-engineering:** Keep solutions simple and focused
3. **Security First:** Avoid OWASP top 10 vulnerabilities
4. **Clean Commits:** Don't commit unnecessary changes

### Code Quality Standards

1. **Only modify what's requested:**
   - Don't add extra features
   - Don't refactor unrelated code
   - Don't add comments to unchanged code

2. **Error Handling:**
   - Only validate at system boundaries (user input, external APIs)
   - Trust internal code and framework guarantees
   - Don't add handling for impossible scenarios

3. **Abstractions:**
   - Don't create utilities for one-time operations
   - Don't design for hypothetical future requirements
   - Prefer simple code over premature abstraction

### File Operations

**DO:**
- Use Read tool for reading files
- Use Edit tool for modifying files
- Use Write tool only for NEW files
- Use Glob for finding files by pattern
- Use Grep for searching file contents

**DON'T:**
- Use `cat`, `head`, `tail` commands
- Use `sed`, `awk` for editing
- Use `echo >` or heredocs for writing files
- Use `find` or `ls` for file discovery

---

## File Handling Conventions

### Line Endings

**Configuration:** Auto-detect text files with LF normalization (`* text=auto`)

- **Cross-platform compatibility:** Enabled
- **Text files:** Automatically normalized to LF on commit
- **Binary files:** Handled automatically

### Diff Drivers

Specialized diff handling configured for:

- **C# Files** (`*.cs`): Uses `csharp` diff driver
- **Document Files**: Uses `astextplain` diff driver
  - Word documents: `*.doc`, `*.docx`, `*.dot`
  - PDFs: `*.pdf`
  - RTF files: `*.rtf`
  - Case-insensitive matching for all document extensions

### When Adding New File Types

If adding a new technology stack, update `.gitattributes` accordingly:

```gitattributes
# For Python projects
*.py    diff=python

# For JavaScript/TypeScript
*.js    diff=javascript
*.ts    diff=typescript

# For binary files that shouldn't be diffed
*.png   binary
*.jpg   binary
```

---

## AI Assistant Instructions

### Core Responsibilities

1. **Read Before Modifying:**
   - ALWAYS read files before suggesting changes
   - Never propose changes to unread code
   - Understand context before making modifications

2. **Task Management:**
   - Use TodoWrite tool for complex tasks (3+ steps)
   - Mark tasks in_progress BEFORE starting work
   - Complete tasks IMMEDIATELY after finishing
   - Only one task in_progress at a time

3. **Communication:**
   - Output text directly to user (not via bash echo)
   - Be concise and professional
   - No emojis unless explicitly requested
   - Provide file references as `file_path:line_number`

### Tool Usage Priority

1. **File Operations:**
   - Read → Edit → Write (in that order)
   - Use specialized tools, not bash commands

2. **Code Search:**
   - Use Task with Explore agent for broad searches
   - Use Glob for file pattern matching
   - Use Grep for content searches

3. **Parallel Operations:**
   - Run independent operations in parallel
   - Never use placeholders in tool calls
   - Wait for dependencies before proceeding

### Security Considerations

**NEVER:**
- Commit files with secrets (.env, credentials.json, etc.)
- Use `--no-verify` or skip hooks without explicit permission
- Force push to main/master branches
- Update git config without permission
- Run destructive git commands without confirmation

**ALWAYS:**
- Validate user input at system boundaries
- Check for OWASP top 10 vulnerabilities
- Review changes before committing
- Use safe git operations with retry logic

### Branch Workflow for AI Assistants

**Current Development Branch:** `claude/claude-md-mkp9p2b5fgg42i4w-urX3J`

1. **All development:** Work on the designated branch
2. **Commits:** Use clear, descriptive messages
3. **Pushing:** Always use `git push -u origin <branch-name>`
4. **Branch naming:** Must start with `claude/` and end with session ID
5. **Never:** Push to different branches without explicit permission

---

## Adding New Projects

### For Starting a New Project

When adding actual code to this repository:

1. **Determine Project Type:**
   - Ask user about technology stack
   - Identify programming language
   - Understand project requirements

2. **Add Essential Files:**
   ```
   README.md              # Project overview and documentation
   .gitignore            # Ignore patterns for chosen stack
   LICENSE               # License file (if applicable)
   ```

3. **Add Technology-Specific Files:**

   **For Node.js/JavaScript:**
   ```
   package.json          # Dependencies and scripts
   .nvmrc               # Node version
   .eslintrc            # Linting configuration
   ```

   **For Python:**
   ```
   requirements.txt     # Dependencies
   setup.py            # Package setup
   .python-version     # Python version
   ```

   **For C#/.NET:**
   ```
   *.csproj            # Project file
   *.sln               # Solution file
   nuget.config        # NuGet configuration
   ```

   **For Rust:**
   ```
   Cargo.toml          # Package manifest
   Cargo.lock          # Dependency lock file
   ```

4. **Add CI/CD Configuration:**
   ```
   .github/workflows/   # GitHub Actions
   Dockerfile          # Container configuration
   docker-compose.yml  # Multi-container setup
   ```

5. **Update .gitattributes:**
   - Add appropriate diff drivers for new file types
   - Configure binary file handling
   - Set merge strategies if needed

6. **Create Initial Structure:**
   ```
   src/                # Source code
   tests/              # Test files
   docs/               # Documentation
   scripts/            # Build/utility scripts
   ```

### Example: Adding a Node.js Project

```bash
# Create .gitignore
echo "node_modules/
dist/
.env
*.log" > .gitignore

# Initialize package.json
npm init -y

# Create source structure
mkdir -p src tests

# Create README
echo "# Hello World Project" > README.md
```

---

## Best Practices Summary

### For AI Assistants Working in This Repository

✅ **DO:**
- Read all relevant files before making changes
- Use TodoWrite for multi-step tasks
- Commit with clear, descriptive messages
- Push to designated branches only
- Use specialized tools over bash commands
- Ask questions when unclear
- Mark todos in_progress/completed appropriately
- Validate security implications
- Include file:line references in responses

❌ **DON'T:**
- Guess or assume code without reading
- Over-engineer simple solutions
- Add unnecessary features or refactoring
- Commit secrets or sensitive data
- Skip git hooks without permission
- Use bash for file operations
- Create premature abstractions
- Force push without explicit approval
- Batch multiple todo completions

### Code Reference Format

When referencing code, use this format:
```
The function is defined in src/example.js:42
```

This allows users to easily navigate to specific locations.

---

## Repository Status

**As of 2026-01-22:**

- ✅ Git repository initialized
- ✅ Cross-platform file handling configured
- ✅ AI assistant guidelines documented
- ⏳ Awaiting project code/content
- ⏳ No README.md (pending project definition)
- ⏳ No .gitignore (pending technology stack selection)
- ⏳ No CI/CD configuration
- ⏳ No LICENSE file

---

## Questions or Clarifications?

If you're an AI assistant working with this repository and encounter ambiguity:

1. **Use AskUserQuestion tool** to clarify requirements
2. **Check this CLAUDE.md** for established conventions
3. **Review git history** for context about previous decisions
4. **Be explicit** about assumptions you're making

Remember: It's better to ask than to guess incorrectly.

---

## Maintenance

This CLAUDE.md file should be updated when:

- Project direction or technology stack is established
- New development conventions are adopted
- Major structural changes occur
- New file types or tools are introduced
- Git workflow changes

**Update Responsibility:** Any AI assistant making significant changes should update relevant sections of this document.

---

*This guide is designed to help AI assistants work effectively and consistently within this repository. For human developers, this serves as documentation of AI-assisted development practices.*
