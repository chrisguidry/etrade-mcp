# Claude Instructions for E*TRADE MCP Server

## Testing

Write tests for new code. The project requires 100% coverage of code
included in the coverage report. Use `pragma: no cover` only for code
the tests cannot exercise, such as interactive OAuth flows and main
blocks. Run `uv run pytest` before committing.
