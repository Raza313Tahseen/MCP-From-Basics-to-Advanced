# 12. MCP Prompts

## 1. Introduction

MCP (Model Context Protocol) provides a standardised way for AI applications to interact with external tools, data sources, and reusable instructions.

**MCP Prompts** are reusable prompt templates exposed by an MCP Server.

They help AI applications use predefined instructions for specific tasks instead of creating every prompt from scratch.

For example, an MCP Server can provide prompts for code review, document summarisation, data analysis, and report generation.

## 2. What Are MCP Prompts?

MCP Prompts are reusable templates that an MCP Server makes available to connected clients.

They can contain predefined instructions, user messages, and arguments that customise the prompt.

An MCP Prompt typically includes:

- **Name:** Identifies the prompt.
- **Description:** Explains its purpose.
- **Arguments:** Defines optional or required input values.
- **Messages:** Contains the structured messages returned by the prompt.

Prompts can help standardise how AI applications perform common tasks.

## 3. Why Do We Need MCP Prompts?

When building AI applications, developers often need to create instructions for different tasks.

Writing and maintaining these instructions separately can lead to repeated work and inconsistent behaviour.

MCP Prompts help developers:

- Reuse prompt templates.
- Standardise task instructions.
- Reduce repeated prompt-writing work.
- Organise prompts separately from application logic.
- Provide structured instructions to AI applications.
- Customise prompts using arguments.

## 4. How MCP Prompts Work

The basic workflow is:

1. An MCP Server defines and exposes Prompts.
2. An MCP Client connects to the server.
3. The client discovers available Prompts using `prompts/list`.
4. The AI application selects a suitable Prompt.
5. The client requests the Prompt using `prompts/get`.
6. The server generates the requested prompt messages.
7. The server returns the messages to the client.
8. The AI application can provide these messages to the LLM.

**Important:** MCP Prompts are typically user-controlled capabilities. The Host application decides when and how to present or use them.

## 5. MCP Prompt Example

Imagine building an AI application that reviews Python code.

Instead of writing code-review instructions repeatedly, an MCP Server can expose a reusable Prompt named `code_review`.

### Prompt Definition

```text
Name: code_review

Description:
Review Python code and identify potential problems.

Arguments:
- code: Python code to review
```

### Example Prompt Content

```text
Review the following Python code.

Identify:
1. Syntax errors
2. Logical errors
3. Performance issues
4. Security vulnerabilities
5. Suggestions for improvement

Python Code:
{code}
```

The application can provide different code snippets using the same Prompt template.

## 6. Important MCP Prompt Methods

MCP provides two main methods for working with Prompts.

### A. prompts/list

This method allows an MCP Client to discover available Prompts on an MCP Server.

Example:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "prompts/list",
  "params": {}
}
```

The server returns information about its available Prompts.

### B. prompts/get

This method allows an MCP Client to retrieve a particular Prompt with its arguments.

Example:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "prompts/get",
  "params": {
    "name": "code_review",
    "arguments": {
      "code": "print('Hello World')"
    }
  }
}
```

The server returns the generated Prompt messages.

## 7. Building MCP Prompts with Python

The official MCP Python SDK supports creating Prompts using FastMCP.

### Example

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Code Review Server")

@mcp.prompt()
def code_review(code: str) -> str:
    """Generate instructions for reviewing Python code."""

    return f"""
    Review the following Python code.

    Identify:
    1. Syntax errors
    2. Logical errors
    3. Performance issues
    4. Security problems
    5. Suggestions for improvement

    Code:
    {code}
    """

if __name__ == "__main__":
    mcp.run()
```

### Explanation

- `FastMCP()` creates an MCP Server.
- `@mcp.prompt()` registers a Prompt.
- `code_review()` defines the reusable prompt template.
- `code` is an argument passed to the Prompt.
- The function returns the generated prompt content.
- `mcp.run()` starts the server.

The SDK handles MCP protocol communication and Prompt registration.

## 8. Real-World Examples of MCP Prompts

| Prompt Name | Purpose |
|---|---|
| `code_review` | Review source code |
| `summarize_document` | Summarise documents |
| `generate_sql` | Generate SQL queries |
| `analyze_data` | Analyse datasets |
| `write_report` | Generate reports |
| `debug_python` | Help debug Python code |

These are illustrative examples. Actual Prompts depend on the MCP Server implementation.

## 9. Difference Between Tools, Resources, and Prompts

| Feature | Tools | Resources | Prompts |
|---|---|---|---|
| Main purpose | Perform operations | Provide data | Provide reusable instructions |
| Primary role | Action | Context | Guidance |
| Identification | Tool name | URI | Prompt name |
| Main interaction | `tools/call` | `resources/read` | `prompts/get` |
| Example | Create a GitHub issue | Read documentation | Review Python code |

## 10. Important Points

- MCP Prompts are reusable prompt templates.
- They are exposed by MCP Servers.
- Prompts can contain predefined instructions and arguments.
- Clients discover Prompts using `prompts/list`.
- Clients retrieve Prompts using `prompts/get`.
- Prompt arguments allow customisation.
- Hosts decide how to present and use retrieved Prompts.

## 11. Key Takeaways

- Prompts provide reusable instructions for AI applications.
- They reduce repeated prompt-writing work.
- They help standardise common AI tasks.
- MCP supports Prompt discovery and retrieval.
- Python functions can be exposed as MCP Prompts using FastMCP.

## 12. Conclusion

MCP Prompts make it easier to organise, reuse, and share instructions across compatible AI applications.

They provide a standardised way for MCP Servers to expose reusable prompt templates.

**Remember:** MCP Prompts = Reusable instructions and templates that guide AI applications.
