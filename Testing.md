# Testing

Testing ensures the reliability and quality of the GitHub MCP Server.

## Testing Strategy

- Unit tests for core logic
- Integration tests for API endpoints
- Linting and static analysis
- Continuous integration (CI)

## Test Workflow

```mermaid
flowchart TD
    A[Write Tests] --> B[Run Tests]
    B --> C[Check Coverage]
    C --> D[Fix Issues]
    D --> E[Submit PR]
    E --> F[CI Runs Tests]
    F --> G[Merge]
```

## Running Tests

```bash
pytest
```

## Related

- [[Development|Development]]
- [[Contributing|Contributing]]
- [[Code Style|Code-Style]]
