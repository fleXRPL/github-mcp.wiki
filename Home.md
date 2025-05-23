# GitHub MCP Server

![GitHub MCP Server](https://raw.githubusercontent.com/garotm/github-mcp/refs/heads/main/img/GitHub_MCP_Server.png)

## Overview

The GitHub MCP Server is a powerful Model Context Protocol (MCP) implementation that enables AI assistants to interact with GitHub repositories through a standardized interface. This server provides a comprehensive set of tools for managing repositories, issues, pull requests, and content, making it easier for AI models to assist with GitHub-related tasks.

## Key Features

- **Repository Management**: List and retrieve repository information
- **Issue Management**: Create and manage issues
- **Pull Request Tools**: Handle pull requests efficiently
- **Content Management**: Access and manage repository content
- **Secure Authentication**: Uses system keychain for secure token management
- **Modern API**: Built with FastAPI for high performance
- **SSE Support**: Real-time updates through Server-Sent Events

## Quick Start

```bash
# Install the package
pip install github-mcp

# Start the server
python -m github_mcp.server
```

## Documentation

- [[Getting Started|Getting-Started]] - Installation and setup guide
- [[Features|Features]] - Detailed feature documentation
- [[API Reference|API-Reference]] - API documentation and tool definitions
- [[Security|Security]] - Security best practices and authentication
- [[FAQ|FAQ]] - Frequently asked questions

## Community

- [GitHub Discussions](https://github.com/garotm/github-mcp/discussions) - Join the conversation
- [Issue Tracker](https://github.com/garotm/github-mcp/issues) - Report bugs or request features
- [Contributing Guide](Contributing) - Help improve the project

## Latest Updates

Check the [[Changelog|Changelog]] for the latest updates and improvements.

## Support

If you need help or have questions:

- Open a [GitHub Issue](https://github.com/garotm/github-mcp/issues)
- Join our [Discussions](https://github.com/garotm/github-mcp/discussions)
- Check the [[FAQ|FAQ]] for common questions

## License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/garotm/github-mcp/blob/main/LICENSE) file for details.
