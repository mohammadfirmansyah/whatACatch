# Contributing to What A Catch

Thank you for your interest in contributing to What A Catch! We welcome contributions from the community and are grateful for your support.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Coding Standards](#coding-standards)
- [Commit Message Guidelines](#commit-message-guidelines)
- [Pull Request Process](#pull-request-process)
- [Testing Guidelines](#testing-guidelines)

## 📜 Code of Conduct

### Our Standards

- Be respectful and inclusive
- Welcome newcomers and help them learn
- Accept constructive criticism gracefully
- Focus on what is best for the community
- Show empathy towards other community members

### Unacceptable Behavior

- Trolling, insulting, or derogatory comments
- Public or private harassment
- Publishing others' private information without permission
- Other conduct which could reasonably be considered inappropriate

## 🤝 How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates.

**When submitting a bug report, include:**
- Clear and descriptive title
- Steps to reproduce the issue
- Expected vs actual behavior
- Screenshots or error messages
- Platform information (iOS, Android, Web)
- React Native and Expo versions

### Suggesting Enhancements

We welcome feature requests and enhancement suggestions!

**When suggesting enhancements, include:**
- Clear and descriptive title
- Detailed explanation of the proposed feature
- Why this feature would be useful
- Example use cases
- Mockups or diagrams (if applicable)

### Pull Requests

We actively welcome your pull requests!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes with clear messages
4. Push to your branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request with detailed description

## 🛠️ Development Setup

### Prerequisites

- Node.js >= 16.0
- npm or yarn
- Expo CLI (optional)
- Git for version control
- A code editor (VS Code recommended)

### Setting Up Your Development Environment

1. **Fork and clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/whatACatch.git
   cd whatACatch
   ```

2. **Install dependencies:**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Verify installation:**
   ```bash
   npm start
   # or
   npx expo start
   ```

4. **Run on your preferred platform:**
   ```bash
   # Android
   npm run android
   
   # iOS (macOS only)
   npm run ios
   
   # Web
   npm run web
   ```

## 💻 Coding Standards

### JavaScript/React Native Code Style

Follow the official [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript).

**Key conventions:**
- Use `const` and `let` instead of `var`
- Use arrow functions for callbacks
- Use destructuring for props
- Maximum line length: 80-100 characters
- Use meaningful variable names

**Example:**
```javascript
// Good
const handleBallClick = () => {
  setAttempts(prevAttempts => prevAttempts + 1);
  setScore(prevScore => prevScore + 1);
};

// Bad
const handleClick = () => {
  setAttempts(attempts + 1);
  setScore(score + 1);
};
```

### Code Comments

- Write comments in **English**
- Use tutorial-style comments that explain concepts clearly
- Comment complex logic and game mechanics
- Avoid obvious comments

**Example:**
```javascript
// Good: Calculate random position within game boundaries
// Restrict to 40% of screen height to keep ball visible
const top = Math.random() * (height * 0.4);

// Bad: Set top position
const top = Math.random() * (height * 0.4);
```

### Code Formatting

Always format your code before committing:

```bash
# If ESLint is configured
npm run lint

# If Prettier is configured
npm run format
```

## 📝 Commit Message Guidelines

We follow [Conventional Commits](https://www.conventionalcommits.org/) specification.

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Type

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, missing semi-colons, etc.)
- `refactor`: Code refactoring without adding features or fixing bugs
- `test`: Adding or updating tests
- `chore`: Maintenance tasks (dependency updates, build process, etc.)
- `perf`: Performance improvements

### Examples

```bash
# Feature
feat(game): add difficulty levels (easy, medium, hard)

# Bug fix
fix(score): correct score calculation when game resets

# Documentation
docs(readme): update installation instructions for Windows

# Refactor
refactor(app): extract game logic to custom hook
```

### Scope

The scope should be the name of the affected component:
- `game`: Game logic and mechanics
- `ui`: User interface components
- `score`: Score tracking system
- `docs`: Documentation files

## 🔄 Pull Request Process

### Before Submitting

1. ✅ Ensure code follows style guidelines
2. ✅ Test on multiple platforms (iOS, Android, Web)
3. ✅ Update documentation if needed
4. ✅ Ensure commit messages follow conventions
5. ✅ Add screenshots for UI changes

### Pull Request Template

When creating a PR, include:

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix (non-breaking change)
- [ ] New feature (non-breaking change)
- [ ] Breaking change
- [ ] Documentation update

## How Has This Been Tested?
Describe the tests you ran

## Screenshots (if applicable)
Add screenshots for UI changes

## Checklist
- [ ] My code follows the style guidelines
- [ ] I have performed a self-review
- [ ] I have commented my code in hard-to-understand areas
- [ ] I have made corresponding changes to documentation
- [ ] My changes generate no new warnings
- [ ] I have tested on iOS, Android, and Web
```

### Review Process

1. At least one maintainer must review your PR
2. All automated checks must pass
3. Requested changes must be addressed
4. Once approved, a maintainer will merge your PR

## 🧪 Testing Guidelines

### Manual Testing

Test your changes on all supported platforms:

- **iOS**: Test on iOS simulator or physical device
- **Android**: Test on Android emulator or physical device
- **Web**: Test on Chrome, Firefox, Safari, Edge

### Testing Checklist

- [ ] Ball movement works correctly
- [ ] Score tracking is accurate
- [ ] Win/lose conditions trigger properly
- [ ] Game reset functionality works
- [ ] UI is responsive on different screen sizes
- [ ] No console errors or warnings
- [ ] Performance is smooth (60 FPS)

## 🎨 UI/UX Guidelines

When making UI changes:

- Maintain consistent color scheme
- Ensure touch targets are at least 44x44 points
- Test on different screen sizes
- Consider accessibility (color contrast, text size)
- Keep animations smooth and purposeful

## 🚀 Feature Ideas

Potential features to implement:

- Difficulty levels (ball speed, size variations)
- High score tracking with local storage
- Sound effects and haptic feedback
- Timer mode (score as many as possible in 30s)
- Multiplayer mode
- Achievement system
- Customizable ball colors and themes

## ❓ Questions?

If you have questions about contributing:
- Open a [GitHub Discussion](https://github.com/mohammadfirmansyah/whatACatch/discussions)
- Create an issue with the `question` label
- Check existing documentation and issues first

## 🙏 Recognition

Contributors will be recognized in:
- CHANGELOG.md for each release
- GitHub Contributors page
- Special mentions for significant contributions

## 📄 License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing to What A Catch! Your efforts help make this game better for everyone. 🎯
