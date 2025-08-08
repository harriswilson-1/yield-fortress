# Contributing to YieldFortress

Thank you for your interest in contributing to YieldFortress! We welcome contributions from developers, designers, documentation writers, and community members.

## 🤝 Code of Conduct

By participating in this project, you agree to abide by our Code of Conduct. Please treat all community members with respect and create a welcoming environment for everyone.

## 🚀 Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) >= 1.0.0
- [Node.js](https://nodejs.org/) >= 16.0.0
- [Git](https://git-scm.com/)
- [Stacks Wallet](https://www.hiro.so/wallet) for testing

### Development Environment Setup

1. **Fork the repository**

   Click the "Fork" button on GitHub to create your own copy.

2. **Clone your fork**

   ```bash
   git clone https://github.com/your-username/yield-fortress.git
   cd yield-fortress
   ```

3. **Install dependencies**

   ```bash
   npm install
   ```

4. **Verify setup**

   ```bash
   clarinet check
   npm test
   ```

## 💻 Development Workflow

### Branch Naming Convention

- `feature/` - New features or enhancements
- `fix/` - Bug fixes
- `docs/` - Documentation updates
- `refactor/` - Code refactoring
- `test/` - Test improvements

Examples:

- `feature/yield-optimization`
- `fix/staking-cooldown-bug`
- `docs/api-documentation`

### Making Changes

1. **Create a new branch**

   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**

   - Follow the existing code style
   - Add tests for new functionality
   - Update documentation as needed

3. **Test your changes**

   ```bash
   # Check contract syntax
   clarinet check
   
   # Run tests
   npm test
   
   # Format code
   clarinet fmt --in-place
   ```

4. **Commit your changes**

   ```bash
   git add .
   git commit -m "Add feature: description of changes"
   ```

   Follow conventional commit format:
   - `feat:` for new features
   - `fix:` for bug fixes
   - `docs:` for documentation
   - `test:` for tests
   - `refactor:` for refactoring

### Pull Request Process

1. **Update your branch**

   ```bash
   git fetch origin
   git rebase origin/main
   ```

2. **Push your changes**

   ```bash
   git push origin feature/your-feature-name
   ```

3. **Create Pull Request**

   - Use a clear, descriptive title
   - Fill out the PR template completely
   - Link related issues
   - Add screenshots for UI changes
   - Request reviews from maintainers

## 📝 Coding Standards

### Clarity Smart Contract Guidelines

- **Naming Conventions**
  - Use kebab-case for function names: `stake-stx`, `create-proposal`
  - Use UPPER_CASE for constants: `ERR-NOT-AUTHORIZED`
  - Use clear, descriptive names for variables

- **Documentation**
  - Add comments for complex logic
  - Document all public functions
  - Include parameter descriptions
  - Explain error conditions

- **Error Handling**
  - Use descriptive error codes
  - Handle all edge cases
  - Provide meaningful error messages

- **Security Best Practices**
  - Validate all inputs
  - Use `asserts!` for critical checks
  - Implement proper access controls
  - Consider reentrancy protection

### TypeScript Test Guidelines

- Write comprehensive test coverage (>90%)
- Test both happy path and error cases
- Use descriptive test names
- Mock external dependencies
- Include integration tests

## 🧪 Testing Requirements

### Running Tests

```bash
# Unit tests
npm test

# Integration tests
clarinet integrate

# Test coverage
npm run test:coverage
```

### Test Categories

1. **Unit Tests** - Test individual functions
2. **Integration Tests** - Test contract interactions
3. **Security Tests** - Test attack vectors
4. **Performance Tests** - Test gas efficiency

### Test Requirements for PRs

- All tests must pass
- New features require corresponding tests
- Bug fixes require regression tests
- Test coverage must not decrease

## 📋 Issue Guidelines

### Bug Reports

Include:

- Clear description of the issue
- Steps to reproduce
- Expected vs actual behavior
- Environment details
- Error messages/logs

### Feature Requests

Include:

- Clear use case description
- Proposed solution
- Alternative approaches considered
- Impact assessment

### Security Issues

**DO NOT** create public issues for security vulnerabilities.
Email [security@yieldfortress.io](mailto:security@yieldfortress.io) instead.

## 🎯 Contribution Areas

### Smart Contract Development

- Core protocol features
- Governance mechanisms
- Security improvements
- Gas optimizations
- Error handling

### Testing & Quality Assurance

- Test coverage improvements
- Security testing
- Performance testing
- Documentation testing

### Documentation

- API documentation
- User guides
- Developer tutorials
- Code comments

### DevOps & Tooling

- CI/CD improvements
- Development tools
- Deployment scripts
- Monitoring solutions

## 🏆 Recognition

Contributors are recognized in several ways:

- Listed in README.md contributors section
- Special Discord role for active contributors
- Priority access to new features
- Potential token rewards for significant contributions

## 📞 Getting Help

- **Discord**: Join our [Discord server](https://discord.gg/yieldfortress)
- **GitHub Discussions**: Use GitHub Discussions for questions
- **Documentation**: Check our [documentation site](https://docs.yieldfortress.io)

## 📜 License

By contributing to YieldFortress, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing to the future of Bitcoin DeFi! 🚀
