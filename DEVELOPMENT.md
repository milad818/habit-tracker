# Development Workflow Guide

## Overview

This project is configured with professional development tools for code quality, type safety, and formatting consistency. These tools ensure maintainable code and can be integrated into CI/CD pipelines.

## Configured Tools

### 1. **TypeScript** - Type Checking

- **Config**: `tsconfig.json`
- **Purpose**: Static type checking to catch errors before runtime
- **Script**: `npm run typecheck`

### 2. **ESLint** - Code Linting

- **Config**: `eslint.config.js`
- **Purpose**: Enforce code quality rules and best practices
- **Scripts**:
  - `npm run lint` - Check for issues
  - `npm run lint:fix` - Auto-fix issues where possible

### 3. **Prettier** - Code Formatting

- **Config**: `.prettierrc.json`
- **Ignore**: `.prettierignore`
- **Purpose**: Consistent code formatting across the project
- **Scripts**:
  - `npm run format` - Format all files
  - `npm run format:check` - Check if files are formatted

### 4. **Lint-staged** - Pre-commit Hooks

- **Config**: `lint-staged` section in `package.json`
- **Purpose**: Run linters only on staged files before commit
- **Runs automatically** on `git commit`

### 5. **Husky** - Git Hooks

- **Config**: `.husky/` directory
- **Purpose**: Enforce quality checks before commits and pushes
- **Hooks**:
  - `pre-commit`: Runs lint-staged on staged files
  - `pre-push`: Runs full validation before push

## Available Scripts

```bash
# Development
npm start                # Start Expo development server
npm run android          # Run on Android
npm run ios              # Run on iOS
npm run web              # Run on web

# Code Quality
npm run lint             # Check for linting issues
npm run lint:fix         # Auto-fix linting issues
npm run typecheck        # Run TypeScript type checking
npm run format           # Format all code files
npm run format:check     # Check code formatting
npm run validate         # Run all checks (lint + typecheck + format:check)
```

## Workflow

### During Development

1. Write your code
2. Run `npm run format` to format your changes
3. Run `npm run lint:fix` to auto-fix linting issues
4. Run `npm run typecheck` to check types

### Before Committing

- Husky's pre-commit hook automatically runs lint-staged
- Only staged files are checked and auto-fixed
- Commit will be blocked if there are unfixable issues

### Before Pushing

- Husky's pre-push hook runs full validation
- Ensures all files pass: linting, type checking, and formatting
- Push will be blocked if validation fails

## CI/CD Integration

A GitHub Actions workflow is configured at `.github/workflows/ci.yml`:

- Runs on push/PR to main and develop branches
- Tests on Node.js 24.x
- Executes all quality checks
- Fails if any check doesn't pass

## Configuration Details

### ESLint Configuration

- Uses Expo's ESLint config
- Integrated with Prettier to avoid conflicts
- Prettier rules treated as errors

### Prettier Configuration

- Single quotes for strings
- 2-space indentation
- 80 character line width
- Trailing commas in ES5
- LF line endings

### TypeScript Configuration

- Strict mode enabled
- Path aliases configured (@/\*)
- Expo's base config extended

## Troubleshooting

### Format check fails in CI

Run `npm run format` locally and commit the changes.

### Lint errors block commit

Review the errors, fix them manually or run `npm run lint:fix`.

### Type errors

Fix TypeScript errors shown by `npm run typecheck` output.

### Husky hooks not running

Ensure Husky is installed: `npm run prepare`

## Best Practices

1. **Run validation before pushing**: `npm run validate`
2. **Format code regularly**: `npm run format`
3. **Fix warnings**: Don't ignore ESLint warnings
4. **Keep dependencies updated**: Regular updates prevent conflicts
5. **Review CI failures**: Fix issues locally before pushing again
