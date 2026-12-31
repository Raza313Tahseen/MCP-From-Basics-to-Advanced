# 10. MCP Tools

## 1. Introduction

MCP (Model Context Protocol) provides a standardised way for AI applications to interact with external tools and services.

**MCP Tools** are functions exposed by an MCP Server that allow AI applications to perform specific operations.

They enable AI applications to go beyond generating text and interact with external systems.

For example, an AI assistant can use MCP Tools to search the internet, retrieve database records, read files, or create GitHub issues.

## 2. What Are MCP Tools?

MCP Tools are executable capabilities provided by an MCP Server.

An MCP Server defines the available tools, their descriptions, input parameters, and expected behaviour.

An MCP Client can discover these tools and request their execution.

Each tool typically includes:

- **Name:** Unique name identifying the tool.
- **Description:** Explains what the tool does.
- **Input Schema:** Defines the arguments required by the tool.
- **Execution Logic:** The operation performed when the tool is called.

## 3. Why Do We Need MCP Tools?

AI models can understand instructions and generate responses, but they need external capabilities to perform real-world operations.

MCP Tools help AI applications:

- Retrieve information from databases.
- Search external services.
- Read and write permitted files.
- Interact with APIs.
- Perform calculations.
- Automate supported operations.

## 4. How MCP Tools Work

The basic workflow is:

1. An MCP Server defines and exposes tools.
2. An MCP Client connects to the server.
3. The client discovers available tools using `tools/list`.
4. The AI application provides suitable tool definitions to the AI model.
5. The model determines whether a tool is required and generates the arguments.
6. The application routes the requested operation through the MCP Client.
7. The client sends a `tools/call` request.
8. The MCP Server executes the tool.
9. The server returns the result.
10. The AI application uses the result to generate a response.

## 5. MCP Tool Example

Imagine creating a calculator MCP Server.

It exposes a tool called `add_numbers`.

### Tool Definition

```json
{
  "name": "add_numbers",
  "description": "Add two numbers together",
  "inputSchema": {
    "type": "object",
    "properties": {
      "a": {
        "type": "number",
        "description": "First number"
      },
      "b": {
        "type": "number",
        "description": "Second number"
      }
    },
    "required": ["a", "b"]
  }
}
```

### Tool Execution

Suppose the AI application needs to calculate:

`25 + 15`

The MCP Client sends a tool request with these arguments:

```json
{
  "name": "add_numbers",
  "arguments": {
    "a": 25,
    "b": 15
  }
}
```

### Expected Result

```text
40
```

The MCP Server executes the operation and returns the result to the client.

## 6. Important MCP Tool Methods

MCP provides two important methods for working with tools.

### A. tools/list

This method allows an MCP Client to discover the tools available on an MCP Server.

Example:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {}
}
```

The server responds with information about its available tools.

### B. tools/call

This method allows an MCP Client to request execution of a specific tool.

Example:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "add_numbers",
    "arguments": {
      "a": 25,
      "b": 15
    }
  }
}
```

The server executes the requested operation and returns the result.

## 7. Building MCP Tools with Python

The official MCP Python SDK supports building MCP servers and exposing tools.

One convenient approach is using FastMCP.

### Example

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Calculator Server")

@mcp.tool()
def add_numbers(a: int, b: int) -> int:
    """Add two numbers together."""
    return a + b

if __name__ == "__main__":
    mcp.run()
```

### Explanation

- `FastMCP` creates an MCP Server.
- `@mcp.tool()` registers a Python function as an MCP Tool.
- `add_numbers()` contains the actual execution logic.
- `mcp.run()` starts the server.

The SDK handles MCP protocol communication and tool registration.

## 8. Real-World Examples of MCP Tools

| Tool Name | Function |
|---|---|
| `search_web` | Search online information |
| `read_file` | Read a permitted file |
| `search_database` | Search database records |
| `create_issue` | Create a GitHub issue |
| `send_email` | Send an email |
| `get_weather` | Retrieve weather information |

These are illustrative tool names. Actual functionality depends on the MCP Server implementation.

## 9. Tool Execution and Security

MCP Tools can perform operations that affect external systems.

Therefore, developers should consider:

- Validate all input arguments.
- Check user permissions.
- Restrict access to sensitive resources.
- Protect API credentials.
- Apply appropriate authentication.
- Require confirmation for sensitive operations when appropriate.
- Handle errors safely.

An AI model requesting a tool call does not automatically mean the operation should be trusted or executed.

## 10. Key Takeaways

- MCP Tools are executable capabilities exposed by MCP Servers.
- Each tool has a name, description, and input schema.
- Clients discover tools using `tools/list`.
- Clients request tool execution using `tools/call`.
- Tools allow AI applications to interact with external systems.
- Python functions can be exposed as MCP Tools using FastMCP.
- Tool execution should include proper validation and security controls.

## 11. Conclusion

MCP Tools make it possible for AI applications to perform operations through external systems using a standardised protocol.

They allow AI applications to move beyond text generation and interact with real-world services.

**Remember:** MCP Tools = Discoverable and executable capabilities provided by an MCP Server.
