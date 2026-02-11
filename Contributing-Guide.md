# Contributing Guide

How to contribute to D1 Database Manager.

## Welcome!

Thank you for considering contributing to D1 Database Manager! This guide will help you get started.

## Ways to Contribute

- 🐛 **Report bugs**
- 💡 **Suggest features**
- 📝 **Improve documentation**
- 🔧 **Submit code changes**
- 🧪 **Write tests**
- 🎨 **Improve UI/UX**

## Getting Started

### Prerequisites

- Node.js 20+
- npm
- Git
- GitHub account

### Development Setup

1. **Fork the repository** on GitHub

2. **Clone your fork:**

```bash
git clone https://github.com/YOUR_USERNAME/d1-manager.git
cd d1-manager
```

3. **Install dependencies:**

```bash
npm install
```

4. **Set up environment:**

```bash
cp .env.example .env
```

5. **Start development servers:**

Terminal 1 - Frontend:

```bash
npm run dev
```

Terminal 2 - Worker:

```bash
npx wrangler dev --config wrangler.dev.toml --local
```

6. **Open http://localhost:5173**

See **[[Local Development]]** for detailed setup.

## Coding Standards

### TypeScript

**Use strict typing:**

```typescript
// ✅ Good
interface Database {
  id: string;
  name: string;
}

// ❌ Bad
const db: any = {...};
```

**Avoid `any`:**

```typescript
// ✅ Good
function process(data: unknown): string {
  // Type narrowing
}

// ❌ Bad
function process(data: any): any {
  // No type safety
}
```

### React

**Use functional components:**

```typescript
// ✅ Good
function MyComponent({ prop }: Props) {
  return <div>{prop}</div>;
}

// ❌ Bad
class MyComponent extends React.Component {
  render() {
    return <div>{this.props.prop}</div>;
  }
}
```

**Use hooks for state:**

```typescript
const [state, setState] = useState<Type>(initialValue);
```

**Custom hooks for reusable logic:**

```typescript
function useCustomHook() {
  // Reusable logic
  return { value, setValue };
}
```

### Styling

**Use Tailwind CSS:**

```typescript
<div className="flex items-center justify-between p-4">
  <h2 className="text-xl font-bold">Title</h2>
</div>
```

**Use shadcn/ui components:**

```typescript
import { Button } from '@/components/ui/button';

<Button variant="destructive">Delete</Button>
```

### Git Commits

**Use Conventional Commits:**

```
feat: add cascade impact simulator
fix: resolve filter URL persistence bug
docs: update API reference
style: format code with prettier
refactor: extract filter logic to utility
test: add tests for query execution
chore: update dependencies
```

**Format:**

```
type(scope): description

[optional body]

[optional footer]
```

**Types:**

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting
- `refactor`: Code restructuring
- `test`: Tests
- `chore`: Maintenance

## Making Changes

### 1. Create Branch

```bash
git checkout -b feature/your-feature-name
```

**Branch naming:**

- `feature/cascade-simulator`
- `fix/filter-bug`
- `docs/update-readme`

### 2. Make Changes

- Write code
- Follow coding standards
- Test your changes
- Update documentation

### 3. Test Locally

**Manual testing:**

- Test in development (mock data)
- Test all affected features
- Check different browsers
- Test mobile responsive

**Optional: Test with production:**

- Deploy to your Cloudflare account
- Test with real D1 databases
- Verify authentication works

See **[[Testing Guide]]** for details.

### 4. Commit Changes

```bash
git add .
git commit -m "feat: add new feature"
```

### 5. Push to Fork

```bash
git push origin feature/your-feature-name
```

### 6. Create Pull Request

1. Go to the original repository
2. Click "New Pull Request"
3. Select your branch
4. Fill out PR template
5. Submit

## Pull Request Guidelines

### PR Title

Use Conventional Commits format:

```
feat: add database comparison feature
fix: resolve table deletion bug
docs: update installation guide
```

### PR Description

Include:

- **What** - What does this PR do?
- **Why** - Why is this change needed?
- **How** - How does it work?
- **Testing** - How was it tested?
- **Screenshots** - For UI changes

**Template:**

```markdown
## Description

Brief description of changes

## Motivation

Why this change is needed

## Changes

- Added X feature
- Fixed Y bug
- Updated Z documentation

## Testing

- [ ] Tested locally with mock data
- [ ] Tested in browser (Chrome, Firefox)
- [ ] Tested mobile responsive
- [ ] Tested with production Worker (optional)

## Screenshots

(if applicable)
```

### Review Process

1. **Automated checks** run
2. **Maintainer reviews** code
3. **Feedback addressed**
4. **Approved and merged**

**Timeline:**

- Initial review: 1-3 days
- Follow-up: As needed
- Merge: After approval

## Reporting Bugs

### Before Reporting

- Check existing issues
- Verify it's reproducible
- Test in latest version

### Bug Report Template

```markdown
## Description

Clear description of the bug

## Steps to Reproduce

1. Go to...
2. Click on...
3. See error

## Expected Behavior

What should happen

## Actual Behavior

What actually happens

## Environment

- OS: Windows 10
- Browser: Chrome 120
- Version: 1.1.1

## Screenshots

(if applicable)

## Additional Context

Any other relevant information
```

[Create bug report](https://github.com/neverinfamous/d1-manager/issues/new)

## Suggesting Features

### Feature Request Template

```markdown
## Feature Description

Clear description of the feature

## Problem It Solves

What problem does this address?

## Proposed Solution

How should it work?

## Alternatives Considered

Other ways to solve this

## Additional Context

Mockups, examples, references
```

[Request feature](https://github.com/neverinfamous/d1-manager/discussions)

## Documentation

### Updating Docs

**When to update:**

- New features added
- API changes
- Configuration changes
- Bug fixes affecting usage

**Files to update:**

- README.md
- Wiki pages
- Code comments
- CHANGELOG.md

### Writing Style

- Clear and concise
- Use examples
- Include code snippets
- Add screenshots for UI
- Use proper formatting

## Code Review

### As Reviewer

**Check for:**

- Code quality
- Test coverage
- Documentation updates
- Breaking changes
- Performance impacts

**Provide:**

- Constructive feedback
- Specific suggestions
- Praise good work
- Clear action items

### As Contributor

**Respond to:**

- All review comments
- Requested changes
- Questions

**Be:**

- Responsive
- Open to feedback
- Professional
- Patient

## Testing

See **[[Testing Guide]]** for complete testing procedures.

**Minimum testing:**

- Local development works
- No console errors
- Features work as expected
- Documentation updated

## Community

### Code of Conduct

See CODE_OF_CONDUCT.md

**Be:**

- Respectful
- Inclusive
- Professional
- Helpful

### Communication

- **GitHub Issues** - Bug reports
- **GitHub Discussions** - Feature requests, questions
- **Pull Requests** - Code contributions

## Recognition

Contributors are recognized in:

- GitHub contributors page
- Release notes
- Documentation credits

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

## Questions?

- Check **[[Troubleshooting]]**
- Ask in [GitHub Discussions](https://github.com/neverinfamous/d1-manager/discussions)
- Review existing issues

## Next Steps

- **[[Local Development]]** - Set up development environment
- **[[Development Workflow]]** - Development workflow details
- **[[Code Style Guide]]** - Detailed code standards
- **[[Testing Guide]]** - Testing procedures

---

**Thank you for contributing to D1 Database Manager!** 🎉
