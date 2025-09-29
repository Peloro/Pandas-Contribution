# Pandas Contributions - Open Source 2025

This repository contains contributions and learning materials for contributing to the [pandas](https://github.com/pandas-dev/pandas) open source project as part of the Open Source 2025 course.

## 📚 About This Project

This folder serves as a workspace for:
- Learning pandas development workflows
- Making meaningful contributions to the pandas ecosystem
- Documenting the contribution process
- Tracking progress and learnings

## 🛠️ Development Setup

### Prerequisites
- Python 3.9+ 
- Git
- C compiler (for building pandas from source)
- Sufficient disk space (~2GB for full development setup)

### Setting Up Development Environment

1. **Fork and Clone pandas repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/pandas.git
   cd pandas
   git remote add upstream https://github.com/pandas-dev/pandas.git
   ```

2. **Create virtual environment**
   ```bash
   python -m venv pandas-dev
   # Windows
   pandas-dev\Scripts\activate
   # Linux/Mac
   source pandas-dev/bin/activate
   ```

3. **Install development dependencies**
   ```bash
   pip install -r requirements-dev.txt
   ```

4. **Build pandas from source**
   ```bash
   python setup.py build_ext --inplace
   ```

5. **Run tests to verify setup**
   ```bash
   python -m pytest pandas/tests/test_algos.py::test_factorize
   ```

## 📂 Folder Structure

```
Pandas/
├── README.md                 # This file
├── contributions/           # Individual contributions
│   ├── issue-XXXXX/        # Work on specific issues
│   └── feature-name/       # Feature development
├── learning/               # Learning materials and notes
│   ├── architecture.md     # Pandas architecture notes
│   ├── testing.md         # Testing guidelines
│   └── code-style.md      # Code style and conventions
├── docs/                  # Documentation contributions
└── scripts/               # Utility scripts for development
```

## 🤝 Contribution Areas

### 1. Good First Issues
- Documentation improvements
- Adding type hints
- Writing tests for existing functionality
- Fixing small bugs

### 2. Documentation
- API documentation improvements
- Tutorial enhancements
- Example code fixes
- Translation contributions

### 3. Code Contributions
- Bug fixes
- Performance improvements
- New features (with prior discussion)
- Test coverage improvements

### 4. Community
- Helping with issue triage
- Code reviews
- Stack Overflow answers
- Community forum participation

## 📝 Contribution Workflow

1. **Find an issue**
   - Browse [good first issues](https://github.com/pandas-dev/pandas/labels/good%20first%20issue)
   - Check [needs info](https://github.com/pandas-dev/pandas/labels/Needs%20Info) labels
   - Look at documentation improvements needed

2. **Claim the issue**
   - Comment on the issue expressing interest
   - Wait for maintainer approval before starting work

3. **Development process**
   ```bash
   # Update your fork
   git checkout main
   git pull upstream main
   
   # Create feature branch
   git checkout -b fix-issue-XXXXX
   
   # Make changes and commit
   git add .
   git commit -m "ENH/BUG/DOC: Brief description"
   
   # Push and create PR
   git push origin fix-issue-XXXXX
   ```

4. **Testing**
   ```bash
   # Run specific tests
   python -m pytest pandas/tests/path/to/test_file.py
   
   # Run all tests (takes long time)
   python -m pytest pandas/tests/
   
   # Check code style
   pre-commit run --all-files
   ```

## 🔗 Useful Resources

### Official Documentation
- [Contributing to pandas](https://pandas.pydata.org/docs/development/contributing.html)
- [Developer Guide](https://pandas.pydata.org/docs/development/)
- [Code Style Guide](https://pandas.pydata.org/docs/development/contributing_codebase.html)

### Community
- [pandas Discourse](https://discuss.pandas.io/)
- [pandas Gitter](https://gitter.im/pydata/pandas)
- [pandas Twitter](https://twitter.com/pandas_dev)

### Development Tools
- [GitHub Issues](https://github.com/pandas-dev/pandas/issues)
- [Pull Requests](https://github.com/pandas-dev/pandas/pulls)
- [CircleCI Builds](https://circleci.com/gh/pandas-dev/pandas)

**Note**: This is a learning repository for educational purposes. All contributions aim to provide real value to the pandas project while serving as a learning exercise for open source development practices.

## License

This learning repository follows the same BSD 3-Clause License as pandas. Contributions made to the actual pandas repository will be under pandas' license terms.
