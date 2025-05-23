# Repository Tools

Repository tools allow you to interact with GitHub repositories.

## Available Tools

- List repositories
- Get repository details

## Example Usage

```json
{
  "name": "list_repositories",
  "parameters": {
    "visibility": "public",
    "sort": "updated"
  }
}
```

## Tool Interaction Flow

```mermaid
sequenceDiagram
    participant User
    participant MCPServer
    participant GitHub
    User->>MCPServer: Call list_repositories
    MCPServer->>GitHub: Fetch repositories
    GitHub-->>MCPServer: Return repo list
    MCPServer-->>User: Return results
```

## Related

- [[Features|Features]]
- [[Issue Tools|Issue-Tools]]
- [[Pull Request Tools|Pull-Request-Tools]]
- [[Content Tools|Content-Tools]]
