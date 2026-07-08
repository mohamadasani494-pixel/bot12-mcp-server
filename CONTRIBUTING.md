# Contributing to Bot12 MCP Server

## Getting Started

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes
4. Test your changes
5. Commit with clear messages: `git commit -m "Add feature: description"`
6. Push to your fork: `git push origin feature/your-feature`
7. Open a Pull Request

## Code Style

- Follow PEP 8 for Python code
- Use type hints
- Add docstrings to functions
- Keep lines under 100 characters

## Testing

```bash
# Run tests
pytest

# Run with coverage
pytest --cov=.

# Test with MCP Inspector
npx @modelcontextprotocol/inspector python bot12_mcp_template.py
```

## Reporting Issues

- Check existing issues first
- Provide clear description
- Include error messages and logs
- Specify your Python version and OS

## Pull Request Process

1. Update README.md if needed
2. Add tests for new functionality
3. Ensure all tests pass
4. Update documentation
5. Request review from maintainers

## Questions?

Open an issue or start a discussion in the repository.

Thanks for contributing! 🎉
