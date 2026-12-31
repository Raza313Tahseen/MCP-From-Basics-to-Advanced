# 11. MCP Resources

## 1. Introduction

MCP (Model Context Protocol) provides a standardised way for AI applications to access external data and information.

**MCP Resources** are capabilities exposed by an MCP Server that allow clients to access data and context.

Unlike Tools, which are primarily used to perform operations, Resources are designed to provide information to AI applications.

For example, an MCP Server can expose project documentation, database information, configuration files, and application logs as Resources.

## 2. What Are MCP Resources?

MCP Resources represent data or content that an MCP Server makes available to connected clients.

They are identified using URIs (Uniform Resource Identifiers).

An MCP Resource typically contains:

- **URI:** Identifies the resource.
- **Name:** Human-readable resource name.
- **Description:** Explains the resource.
- **MIME Type:** Describes the content format, when provided.

Resources can contain different types of information, including text and binary content.

## 3. Why Do We Need MCP Resources?

AI applications need relevant information to understand user requests and generate accurate responses.

However, this information may exist outside the AI model in databases, documents, files, or other systems.

MCP Resources provide a standardised way to expose this information.

They help AI applications:

- Access external data.
- Retrieve project documentation.
- Read permitted files.
- Access structured information.
- Provide relevant context to LLMs.
- Separate data access from application logic.

## 4. How MCP Resources Work

The basic workflow is:

1. An MCP Server defines and exposes Resources.
2. An MCP Client connects to the server.
3. The client discovers available Resources using `resources/list`.
4. The AI application identifies the relevant Resource.
5. The client requests the Resource using `resources/read`.
6. The server retrieves the requested content.
7. The server returns the Resource content.
8. The AI application can provide that content as context to the LLM.

**Important:** Resource discovery and retrieval do not automatically mean that an LLM reads every Resource. The Host application decides how to use the returned content.

## 5. MCP Resource Example

Imagine building an AI assistant that answers questions about a software project.

The MCP Server exposes a Resource containing project documentation.

### Resource Information

```json
{
  "uri": "file:///project/README.md",
  "name": "Project Documentation",
  "description": "Contains project information and setup instructions",
  "mimeType": "text/markdown"
}
```

The MCP Client can discover this Resource and request its content.

### Expected Resource Content

```text
Project Name: AI Assistant

Technologies:
- Python
- FastAPI
- SQLite

Description:
An AI-powered assistant that answers user questions.
```

The AI application can use this information to answer questions about the project.

## 6. Important MCP Resource Methods

MCP provides several methods for working with Resources.

### A. resources/list

This method allows an MCP Client to discover available Resources.

Example:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "resources/list",
  "params": {}
}
```

The server returns a list of available Resources.

### B. resources/read

This method allows an MCP Client to retrieve the content of a particular Resource.

Example:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "resources/read",
  "params": {
    "uri": "file:///project/README.md"
  }
}
```

The server returns the requested Resource content.

### C. resources/templates/list

This method allows clients to discover Resource Templates exposed by a server.

Resource Templates can describe parameterised URI patterns for accessing dynamic resources.

### D. resources/subscribe

This method allows clients to subscribe to supported Resources to receive notifications when their content changes.

Subscription support depends on the server implementation.

## 7. Building MCP Resources with Python

The official MCP Python SDK supports creating Resources using FastMCP.

### Example

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Documentation Server")

@mcp.resource("project://documentation")
def get_documentation() -> str:
    """Provide project documentation."""
    return """
    Project: AI Assistant

    Technologies:
    - Python
    - FastAPI
    - SQLite

    Description:
    An AI-powered assistant.
    """

if __name__ == "__main__":
    mcp.run()
```

### Explanation

- `FastMCP()` creates an MCP Server.
- `@mcp.resource()` registers a Resource.
- `project://documentation` identifies the Resource.
- `get_documentation()` provides the Resource content.
- `mcp.run()` starts the server.

The SDK handles the MCP protocol communication.

## 8. Resource Templates

Sometimes, an application needs to access multiple resources using dynamic identifiers.

For example, an application may need to retrieve different customer records.

A Resource Template can define a URI pattern:

```text
customer://{customer_id}/details
```

Examples:

```text
customer://101/details
customer://102/details
customer://103/details
```

The client can use the template to identify resources for different customers.

## 9. Difference Between Resources and Tools

| Feature | Resources | Tools |
|---|---|---|
| Main purpose | Provide data | Perform operations |
| Primary role | Context | Action |
| Interaction | Read resource content | Request tool execution |
| Identification | URI | Tool name |
| Main methods | `resources/list`, `resources/read` | `tools/list`, `tools/call` |
| Example | Read project documentation | Create a GitHub issue |

**Important:** Resources are generally designed for reading information, while Tools represent executable operations. A tool can also return information as its result.

## 10. Real-World Examples

| Resource | Purpose |
|---|---|
| `project://documentation` | Access project documentation |
| `file:///logs/app.log` | Access application logs |
| `database://customers` | Access customer information |
| `config://application` | Access application configuration |
| `report://monthly-sales` | Access sales reports |

These are illustrative URI examples. Actual Resources depend on the MCP Server implementation.

## 11. Important Points

- Resources expose data and information through MCP Servers.
- Each Resource is identified by a URI.
- Resources can contain text or binary content.
- Clients discover Resources using `resources/list`.
- Clients retrieve content using `resources/read`.
- Resource Templates support parameterised resource access.
- Resource subscriptions can provide change notifications when supported.
- The Host determines how retrieved Resource content is provided to the AI model.

## 12. Key Takeaways

- Resources provide information to AI applications.
- They help applications access external context.
- Resources are identified using URIs.
- MCP provides standard methods for discovering and reading Resources.
- Resource Templates support dynamic resource identification.
- Resources and Tools have different responsibilities.

## 13. Conclusion

MCP Resources provide a standardised mechanism for exposing external data and information to AI applications.

They help AI assistants access relevant context from files, databases, documentation, and other connected systems.

**Remember:** MCP Resources = Data and context that an MCP Server makes available to clients.
