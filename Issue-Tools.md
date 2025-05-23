# Issue Tools

Issue tools allow you to manage GitHub issues.

## Available Tools

- List issues
- Create issue

## Example Usage

```json
{
  "name": "list_issues",
  "parameters": {
    "owner": "octocat",
    "repo": "Hello-World",
    "state": "open"
  }
}
```

## Tool Interaction Flow

```mermaid
sequenceDiagram
    participant User
    participant MCPServer
    participant GitHub
    User->>MCPServer: Call list_issues
    MCPServer->>GitHub: Fetch issues
    GitHub-->>MCPServer: Return issues
    MCPServer-->>User: Return results
```

## Related

- [[Features|Features]]
- [[Repository Tools|Repository-Tools]]
- [[Pull Request Tools|Pull-Request-Tools]]
- [[Content Tools|Content-Tools]]
