# CLAUDE.md - AI Assistant Guidelines for BP-Assistant

This file provides guidance for AI assistants working with the BP-Assistant codebase.

## Project Overview

**BP-Assistant** is a project under development. This repository is being initialized and the codebase structure will evolve as development progresses.

**Repository:** breakpointbox-Developer/BP-Assistant

## Repository Status

This is a newly initialized repository. As the project develops, this document should be updated to reflect:
- The chosen technology stack
- Architecture decisions
- Development workflows
- Code conventions

## Quick Reference

### Getting Started

```bash
# Clone the repository
git clone <repository-url>
cd BP-Assistant

# TODO: Add setup instructions as the project develops
```

### Common Commands

```bash
# TODO: Add common development commands
# Example placeholders:
# npm install          # Install dependencies
# npm run dev          # Start development server
# npm run build        # Build for production
# npm test             # Run tests
# npm run lint         # Run linter
```

## Project Structure

```
BP-Assistant/
├── CLAUDE.md          # AI assistant guidelines (this file)
├── README.md          # Project documentation (TODO)
└── [src/]             # Source code (TODO)
```

As the project develops, update this section with the actual directory structure.

## Development Guidelines

### Code Style

<!-- Update these guidelines based on the project's chosen conventions -->

- Follow consistent naming conventions
- Write clear, self-documenting code
- Add comments for complex logic
- Keep functions focused and single-purpose

### Git Workflow

1. **Branching Strategy:**
   - `main` or `master`: Production-ready code
   - Feature branches: `feature/<description>`
   - Bug fixes: `fix/<description>`
   - Claude AI branches: `claude/<session-id>`

2. **Commit Messages:**
   - Use clear, descriptive commit messages
   - Start with a verb (Add, Fix, Update, Remove, Refactor)
   - Keep the first line under 72 characters
   - Reference issues when applicable

3. **Pull Requests:**
   - Provide clear descriptions
   - Include testing notes
   - Request review when ready

### Testing

<!-- Update with actual testing requirements -->

- Write tests for new features
- Ensure existing tests pass before committing
- Follow the testing patterns established in the codebase

## AI Assistant Instructions

### When Working on This Repository

1. **Before Making Changes:**
   - Read relevant existing code before modifying
   - Understand the project structure
   - Check for existing patterns and conventions

2. **Code Quality:**
   - Follow established code style
   - Don't introduce security vulnerabilities
   - Keep changes focused on the requested task
   - Avoid over-engineering

3. **Documentation:**
   - Update this CLAUDE.md when adding significant features
   - Keep README.md current with setup instructions
   - Document non-obvious code decisions

4. **Git Operations:**
   - Commit with clear, descriptive messages
   - Push to designated branches only
   - Never force push without explicit permission

### Key Files to Know

| File | Purpose |
|------|---------|
| `CLAUDE.md` | AI assistant guidelines (this file) |
| `README.md` | Project documentation |
| `package.json` | Dependencies and scripts (if Node.js) |
| `requirements.txt` | Dependencies (if Python) |

## Architecture Notes

<!-- Add architecture documentation as the project develops -->

This section should be updated to include:
- High-level architecture diagrams
- Key design decisions
- Integration points
- Data flow descriptions

## Troubleshooting

### Common Issues

<!-- Add common issues and solutions as they are discovered -->

1. **Issue:** TBD
   - **Solution:** TBD

## Contributing

<!-- Update with contribution guidelines -->

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## Changelog

### Initial Setup (November 2025)
- Created CLAUDE.md with project template
- Initialized repository structure

---

**Note:** This document should be kept up-to-date as the project evolves. AI assistants should update this file when making significant changes to the codebase or discovering new conventions.
