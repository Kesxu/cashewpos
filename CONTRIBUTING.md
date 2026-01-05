# Contributing to CashewPOS

First off, thank you for considering contributing to CashewPOS! It's people like you that make CashewPOS such a great tool.

## Code of Conduct

This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check the existing issues as you might find out that you don't need to create one. When you are creating a bug report, please include as many details as possible:

* **Use a clear and descriptive title**
* **Describe the exact steps which reproduce the problem**
* **Provide specific examples to demonstrate the steps**
* **Describe the behavior you observed after following the steps**
* **Explain which behavior you expected to see instead and why**
* **Include screenshots if possible**

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, please include:

* **Use a clear and descriptive title**
* **Provide a step-by-step description of the suggested enhancement**
* **Provide specific examples to demonstrate the steps**
* **Describe the current behavior and explain which behavior you expected to see instead**
* **Explain why this enhancement would be useful**

### Pull Requests

* Fill in the required template
* Do not include issue numbers in the PR title
* Follow the JavaScript/React styleguide
* Include screenshots and animated GIFs in your pull request whenever possible
* End all files with a newline
* Avoid platform-dependent code

## Development Setup

1. **Fork and clone the repo**
```bash
git clone https://github.com/yourusername/cashewpos.git
cd cashewpos
```

2. **Install dependencies**
```bash
npm install
cd server && npm install && cd ..
```

3. **Create a branch**
```bash
git checkout -b feature/my-new-feature
```

4. **Make your changes**
- Write clean, readable code
- Follow existing code style
- Add comments for complex logic
- Update documentation if needed

5. **Test your changes**
```bash
npm run dev
```

6. **Commit your changes**
```bash
git add .
git commit -m "Add some feature"
```

7. **Push to your fork**
```bash
git push origin feature/my-new-feature
```

8. **Create a Pull Request**

## Styleguide

### Git Commit Messages

* Use the present tense ("Add feature" not "Added feature")
* Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
* Limit the first line to 72 characters or less
* Reference issues and pull requests liberally after the first line

### JavaScript Styleguide

* Use 2 spaces for indentation
* Prefer `const` over `let`, avoid `var`
* Use template literals for string interpolation
* Use arrow functions when possible
* Use meaningful variable names
* Add JSDoc comments for functions

### React Styleguide

* Use functional components with hooks
* Keep components small and focused
* Use meaningful component names
* Props should be destructured
* Use PropTypes or TypeScript for type checking
* Keep state as local as possible

### CSS/Tailwind Styleguide

* Use Tailwind utility classes
* Follow mobile-first approach
* Use custom classes sparingly
* Keep animations smooth (200-300ms)
* Maintain consistent spacing

## Project Structure

```
src/
├── components/       # Reusable components
│   ├── main/        # Main app components
│   └── ...          # Shared components
├── pages/           # Page components
├── store/           # State management
├── data/            # Static data
├── lib/             # Utilities and helpers
└── constants/       # Constants and configs
```

## Testing

* Write tests for new features
* Ensure all tests pass before submitting PR
* Test on multiple browsers
* Test responsive design

## Documentation

* Update README.md if needed
* Add JSDoc comments to functions
* Update CHANGELOG.md
* Document new features

## Questions?

Feel free to open an issue with your question or reach out to the maintainers.

Thank you for contributing! 🎉
