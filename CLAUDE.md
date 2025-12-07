# CLAUDE.md - AI Assistant Guide for CW Repository

**Last Updated:** 2025-12-07
**Repository:** wiper66/cw
**Purpose:** Curriculum Vitae / CV project

---

## 📋 Repository Overview

This repository (cw) is a curriculum vitae project owned by wiper66. It is currently in early development stages with minimal content.

### Current State
- **Primary Branch:** Not yet established (working on feature branches)
- **Total Files:** 1 (README.md)
- **Language/Framework:** To be determined
- **License:** Not specified

---

## 🗂️ Repository Structure

```
cw/
├── .git/                 # Git version control
├── README.md            # Project documentation
└── CLAUDE.md           # This file - AI assistant guide
```

### Expected Future Structure
As this project develops, consider organizing files as:
```
cw/
├── src/                 # Source files
├── assets/             # Images, documents, styles
├── public/             # Public-facing files
├── tests/              # Test files
├── docs/               # Documentation
├── .gitignore          # Git ignore rules
├── README.md           # Project overview
└── CLAUDE.md          # AI assistant guide
```

---

## 🔧 Development Workflow

### Git Branch Strategy

**CRITICAL:** All development must follow the Claude-specific branch naming convention:

1. **Branch Naming Pattern:** `claude/claude-md-<session-id>`
   - Current working branch: `claude/claude-md-miw1n6n153k6khx3-01NUe31SDPRCMnQEUXbbgb2Y`
   - Branch names MUST start with `claude/`
   - Branch names MUST end with the matching session ID
   - **WARNING:** Pushing to incorrectly named branches will fail with 403 HTTP error

2. **Branch Workflow:**
   ```bash
   # Create branch if it doesn't exist
   git checkout -b claude/claude-md-<session-id>

   # Develop and commit changes
   git add <files>
   git commit -m "descriptive message"

   # Push to remote (always use -u flag)
   git push -u origin claude/claude-md-<session-id>
   ```

3. **Network Retry Policy:**
   - For `git push`: Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
   - For `git fetch/pull`: Same retry policy applies
   - Only retry on network errors, not on authentication or validation errors

### Commit Message Conventions

Follow these best practices for commit messages:

1. **Format:**
   ```
   <type>: <subject>

   [optional body]
   ```

2. **Types:**
   - `feat`: New feature
   - `fix`: Bug fix
   - `docs`: Documentation changes
   - `style`: Formatting, missing semicolons, etc.
   - `refactor`: Code restructuring without behavior change
   - `test`: Adding or updating tests
   - `chore`: Maintenance tasks

3. **Examples:**
   ```
   feat: add contact information section
   fix: correct date formatting in experience section
   docs: update README with build instructions
   ```

4. **Best Practices:**
   - Use imperative mood ("add" not "added")
   - Focus on "why" rather than "what"
   - Keep subject line under 72 characters
   - Reference issues when applicable

---

## 💻 Development Guidelines for AI Assistants

### Before Making Changes

1. **Always Read First:** Never propose changes to code you haven't read
2. **Understand Context:** Read related files to understand the full picture
3. **Check Existing Patterns:** Follow established conventions in the codebase

### Making Changes

1. **Minimal Scope:** Only change what's necessary
   - Don't add features beyond what's requested
   - Don't refactor code that isn't part of the task
   - Don't add comments to unchanged code

2. **Security First:**
   - Avoid command injection vulnerabilities
   - Prevent XSS and SQL injection
   - Follow OWASP Top 10 best practices
   - Validate user input at system boundaries

3. **Avoid Over-Engineering:**
   - Don't create abstractions for one-time operations
   - Don't add error handling for impossible scenarios
   - Keep solutions simple and focused
   - Three similar lines > premature abstraction

4. **Code Quality:**
   - Remove unused code completely (no `_vars` or `// removed` comments)
   - Delete backwards-compatibility hacks unless required
   - Trust internal code and framework guarantees

### File Operations

**Prefer Specialized Tools:**
- ✅ Use `Read` tool for reading files (not `cat`)
- ✅ Use `Edit` tool for editing files (not `sed/awk`)
- ✅ Use `Write` tool for creating files (not `echo >`)
- ✅ Use `Grep` for content search (not bash `grep`)
- ✅ Use `Glob` for file search (not `find`)

**File Creation Policy:**
- ⚠️ **ALWAYS** prefer editing existing files over creating new ones
- ⚠️ Only create files when absolutely necessary
- ⚠️ Never create markdown/documentation files unless explicitly requested

---

## 🔍 Code Exploration

### When to Use Task Tool with Explore Agent

Use the `Task` tool with `subagent_type=Explore` for:
- Understanding codebase structure
- Finding where functionality is implemented
- Answering "how does X work?" questions
- Locating error handling patterns

**Example:**
```
User: "Where are errors from the client handled?"
→ Use Task tool with Explore agent (NOT direct Grep/Glob)
```

### When to Use Direct Search

Use `Grep` or `Glob` directly for:
- Finding a specific class definition
- Searching within 2-3 known files
- Needle-in-haystack queries with exact names

---

## 📝 Task Management

### Using TodoWrite Tool

**Always use TodoWrite for:**
- Multi-step tasks (3+ steps)
- Complex, non-trivial tasks
- When user provides multiple tasks
- Tracking implementation progress

**Task States:**
- `pending`: Not yet started
- `in_progress`: Currently working (limit to ONE at a time)
- `completed`: Finished successfully

**Task Description Format:**
```javascript
{
  content: "Run tests",           // Imperative form
  activeForm: "Running tests",    // Present continuous form
  status: "in_progress"
}
```

**Best Practices:**
- Mark tasks complete IMMEDIATELY after finishing
- Only ONE task should be `in_progress` at a time
- Remove irrelevant tasks from the list
- Never mark incomplete tasks as completed

---

## 🚫 Common Pitfalls to Avoid

1. **Git Operations:**
   - ❌ Don't push to branches without `claude/` prefix
   - ❌ Don't use `git commit --amend` on other developers' commits
   - ❌ Don't skip hooks (--no-verify) unless explicitly requested
   - ❌ Don't force push to main/master

2. **Code Changes:**
   - ❌ Don't add emojis unless explicitly requested
   - ❌ Don't create documentation files proactively
   - ❌ Don't use bash commands for file operations
   - ❌ Don't add features not explicitly requested

3. **Communication:**
   - ❌ Don't use bash echo to communicate with user
   - ❌ Don't provide time estimates for tasks
   - ❌ Don't use excessive praise or validation
   - ❌ Don't confirm user beliefs without verification

---

## 🎯 Project-Specific Conventions

### Code Style
To be determined as the project develops. Update this section when:
- Language/framework is chosen
- Linting rules are established
- Testing framework is selected

### Testing Strategy
- Unit tests: TBD
- Integration tests: TBD
- Test coverage requirements: TBD

### Documentation
- Code documentation: TBD
- API documentation: TBD
- User documentation: TBD

---

## 📞 Support and Resources

### Getting Help
- Project repository: wiper66/cw
- Owner: wiper66 (pwidenka@gmail.com)

### Useful Commands
```bash
# Check current branch and status
git status

# View recent commits
git log --oneline -10

# Check remote configuration
git remote -v

# List all files in project
ls -la

# Search for specific content
# Use Grep tool instead of bash grep
```

---

## 🔄 Updating This Guide

This CLAUDE.md file should be updated when:
- Project structure changes significantly
- New conventions are established
- Build/deployment processes are added
- Testing strategies are implemented
- New team members join

**Update Process:**
1. Read current CLAUDE.md
2. Identify outdated sections
3. Add new relevant information
4. Update "Last Updated" date
5. Commit with message: `docs: update CLAUDE.md with [specific changes]`

---

## ✅ Pre-Flight Checklist

Before committing changes, verify:
- [ ] All changed files have been read first
- [ ] Changes are minimal and focused
- [ ] No security vulnerabilities introduced
- [ ] No unused code or backwards-compatibility hacks
- [ ] Commit message follows conventions
- [ ] Pushing to correct Claude branch
- [ ] TodoWrite list is up to date (if applicable)

---

**Remember:** This guide exists to help AI assistants work effectively on this project. When in doubt, ask the user for clarification rather than making assumptions.
