# 09. MCP Core Primitives

## 1. Introduction

MCP (Model Context Protocol) provides a standardised way for AI applications to interact with external tools, data sources, and services.

To support these interactions, MCP defines three important server-side primitives:

1. Tools
2. Resources
3. Prompts

These primitives represent the main capabilities that an MCP Server can expose to an MCP Client.

Understanding these three concepts is essential before building MCP servers and clients.

## 2. What Are MCP Primitives?

MCP primitives are the fundamental capabilities defined by the Model Context Protocol.

They help MCP servers provide different types of functionality to connected AI applications.

The three main primitives are:

- **Tools:** Allow AI applications to perform operations.
- **Resources:** Allow AI applications to access data and information.
- **Prompts:** Provide reusable prompt templates and structured instructions.

## 3. Tools

**Tools** are functions exposed by an MCP Server that an AI application can discover and request to execute.

They allow AI applications to interact with external systems and perform operations.

### Examples

- Search the internet.
- Read a file.
- Send an email.
- Retrieve database records.
- Create a GitHub issue.

### How Tools Work

1. The MCP Server exposes available tools.
2. The MCP Client discovers the tools.
3. The AI application determines when a tool is needed.
4. The client sends a tool execution request.
5. The server executes the requested operation.
6. The result is returned to the client.

### Example Tool

```python
def add_numbers(a: int, b: int) -> int:
    return a + b
```

An MCP Server could expose this function as a tool named `add_numbers`.

## 4. Resources

**Resources** are data or information exposed by an MCP Server that clients can access.

They provide context to AI applications without necessarily performing an operation.

Resources are identified using URIs (Uniform Resource Identifiers).

### Examples

- Documents
- Database information
- Configuration files
- Application logs
- Project documentation

### How Resources Work

1. The MCP Server exposes available resources.
2. The MCP Client discovers the resources.
3. The client requests a particular resource.
4. The server returns the requested data.

### Example Resource

Imagine a server exposing a project documentation resource:

```text
file:///project/README.md
```

An MCP Client can request this resource to retrieve the project documentation.

## 5. Prompts

**Prompts** are reusable prompt templates exposed by an MCP Server.

They help AI applications use predefined instructions and structured messages for specific tasks.

### Examples

- Code review prompts.
- Document summarisation prompts.
- SQL query generation prompts.
- Data analysis prompts.
- Customer support prompts.

### How Prompts Work

1. The MCP Server exposes available prompts.
2. The MCP Client discovers the prompts.
3. The client requests a particular prompt.
4. The server returns the prompt messages.
5. The AI application can use those messages in its conversation with the model.

### Example Prompt

```text
Prompt Name: code_review

Instructions:
Review the provided Python code.

Identify:
1. Bugs
2. Performance issues
3. Security problems
4. Suggestions for improvement
```

## 6. Difference Between Tools, Resources, and Prompts

| Feature | Tools | Resources | Prompts |
|---|---|---|---|
| Purpose | Perform operations | Provide data | Provide reusable instructions |
| Main role | Action | Context | Guidance |
| Interaction | Tool execution | Resource access | Prompt retrieval |
| Example | Send an email | Read a document | Code review template |
| Common methods | `tools/list`, `tools/call` | `resources/list`, `resources/read` | `prompts/list`, `prompts/get` |

## 7. Real-World Example

Imagine building an AI-powered project management assistant.

The MCP Server exposes the following capabilities:

### Tools

- `create_task`
- `update_task`
- `delete_task`

These tools perform operations on project tasks.

### Resources

- `project://tasks`
- `project://team-members`
- `project://project-details`

These resources provide project information.

### Prompts

- `summarize_project`
- `review_task`
- `generate_weekly_report`

These prompts provide reusable instructions for the AI application.

Using these three primitives, the AI application can access project information, perform operations, and use structured instructions.

## 8. Important MCP Methods

| Primitive | Discovery Method | Interaction Method |
|---|---|---|
| Tools | `tools/list` | `tools/call` |
| Resources | `resources/list` | `resources/read` |
| Prompts | `prompts/list` | `prompts/get` |

## 9. Important Points

- MCP defines three main server-side primitives.
- Tools are used for operations.
- Resources are used to expose data.
- Prompts provide reusable prompt templates.
- MCP Clients can discover server capabilities.
- Each primitive has its own protocol methods.
- Servers can expose one or multiple primitives.

## 10. Key Takeaways

- Tools allow AI applications to perform operations.
- Resources provide access to information.
- Prompts provide reusable instructions.
- All three are important parts of MCP.
- They help MCP servers provide different capabilities to AI applications.

## 11. Conclusion

MCP primitives define what an MCP Server can provide to an AI application.

Tools handle operations, Resources provide information, and Prompts provide reusable instructions.

**Remember:**

- Tools = Actions
- Resources = Data
- Prompts = Instructions
