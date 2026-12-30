# Contributing to setup-covdbg

Thank you for your interest in contributing to setup-covdbg!

## Development Setup

1. Fork and clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

## Making Changes

1. Make your changes in the `src/` directory
2. Build the TypeScript code:
   ```bash
   npm run build
   ```
3. Package the action for distribution:
   ```bash
   npm run package
   ```
4. Commit both the source changes and the compiled `dist/` files

## Testing

Test your changes with GitHub Actions:

1. Push your branch and open a pull request against `main`
2. The test workflow will run automatically on Windows runners
3. Verify that covdbg is properly downloaded and added to PATH

## Project Structure

- `src/main.ts` - Main action logic
- `action.yml` - Action metadata and configuration
- `dist/` - Compiled and bundled action code (must be committed)
- `.github/workflows/` - CI/CD workflows

## Code Style

- Follow existing TypeScript conventions
- Use meaningful variable names
- Add comments for complex logic
- Keep error messages clear and helpful

## Pull Request Process

1. Update documentation if needed
2. Ensure all tests pass
3. Update the README.md with details of changes if applicable
4. Your PR will be reviewed by maintainers

## Releasing

The action version is independent of the covdbg version selected through the `version` input. Choose a new version higher than the last release in its major line. For example, to release `1.1.2`:

1. As a maintainer, start from current `main` with Node.js 24 and prepare the release on a branch:

   ```bash
   git fetch origin main
   git switch -c release/v1.1.2 origin/main
   npm ci
   npm version 1.1.2 --no-git-tag-version
   npm run package
   git add package.json package-lock.json dist/
   git commit -m "chore: prepare v1.1.2"
   git push -u origin release/v1.1.2
   ```

2. Open a normal pull request to `main` with your own GitHub account so CI runs. Summarize the changes since the previous release in the PR description and use a descriptive title for GitHub's generated changelog. Wait for all five Windows checks and approval of the latest push, then squash merge.
3. Confirm the release merge is at the tip of `main`. Run **Release** on `main` with the exact merged version, without `v`:

   ```bash
   gh workflow run release.yml --ref main -f version=1.1.2
   ```

The workflow tags the reviewed commit without rebuilding or pushing a branch. It creates the annotated `v1.1.2` tag, moves `v1` for `liasoft/setup-covdbg@v1` and publishes a GitHub Release with generated notes. If publication fails after tagging, rerun the job while `main` and both tags still point to that commit. Never move a published version tag.

## Questions?

Open an issue for discussion or clarification.
