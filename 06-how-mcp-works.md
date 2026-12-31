# 06. How MCP Works

## 1. Introduction

Model Context Protocol (MCP) allows AI applications to communicate with external tools, data sources, and services through a standardised protocol.

It follows a client-server architecture where the MCP Host manages the application, the MCP Client handles communication, and the MCP Server provides capabilities.

MCP uses JSON-RPC 2.0 for exchanging structured messages between clients and servers.

## 2. How MCP Works – Overview

The basic workflow involves the following steps:

1. An AI application starts and creates an MCP Client.
2. The MCP Client establishes a connection with an MCP Server.
3. The client and server initialise their communication.
4. The client discovers the server's available capabilities.
5. The AI application determines when a capability is needed.
6. The client sends a request to the server.
7. The server processes the request and returns a result.
8. The AI application uses the result to generate a response.

## 3. Step-by-Step MCP Workflow

### Step 1: Connection Establishment

The MCP Host starts an MCP Client and connects it to an MCP Server.

Depending on the transport, communication can happen through:

- Standard Input/Output (stdio) for local communication.
- Streamable HTTP for remote communication.

### Step 2: Initialization

After establishing the connection, the client and server perform an initialization process.

During initialization:

- The client sends an initialization request.
- The server responds with its protocol version and capabilities.
- The client sends an initialized notification.

This establishes the protocol session.

### Step 3: Capability Discovery

After initialization, the client can discover the capabilities supported by the server.

MCP servers can expose three main primitives:

- **Tools:** Functions that can perform operations.
- **Resources:** Data or information that clients can access.
- **Prompts:** Reusable prompt templates.

For example, a GitHub MCP Server might expose tools for searching repositories and retrieving issues.

### Step 4: Tool Selection

When a user requests an operation, the AI application determines whether an available MCP tool can help.

For example:

User request:

"Search for Python repositories on GitHub."

The AI application may select a GitHub search tool.

### Step 5: Tool Execution Request

The MCP Client sends a tool execution request to the MCP Server.

For example, the request may use the `tools/call` method with the selected tool name and its arguments.

### Step 6: Server Processes the Request

The MCP Server receives the request and executes the corresponding operation.

It may communicate with:

- External APIs
- Databases
- File systems
- Other services

The server returns the operation result to the client.

### Step 7: Result Returned to the AI Application

The MCP Client receives the server's response.

The Host makes the result available to the AI model, which can use it to prepare a response for the user.

### Step 8: Final Response

The AI application presents the generated response to the user.

For example:

"I found several Python repositories on GitHub."

## 4. MCP Workflow Diagram

```text
             USER
               |
               v
         User Request
               |
               v
          MCP HOST
          AI Application
               |
               v
          MCP CLIENT
               |
               v
       Connection & Initialization
               |
               v
       Capability Discovery
               |
               v
         Tool Selection
               |
               v
        tools/call Request
               |
               v
          MCP SERVER
               |
               v
       External Service/API
               |
               v
        Tool Execution Result
               |
               v
          MCP CLIENT
               |
               v
           MCP HOST
               |
               v
          AI Response
               |
               v
              USER
```

## 5. Example: MCP with a Database

Imagine building an AI assistant that can retrieve customer information from a database.

The MCP Server exposes a tool:

`get_customer_details`

The user asks:

"Find the details of customer 101."

The workflow:

1. The user sends the request to the AI application.
2. The AI application identifies the required database operation.
3. The MCP Client sends a tool call request to the Database MCP Server.
4. The server validates the request and its permissions.
5. The server queries the database.
6. The server returns the customer information.
7. The AI model uses the returned information.
8. The application displays the result to the user.

## 6. Important MCP Methods

Some important MCP protocol methods include:

| Method | Purpose |
|---|---|
| `initialize` | Starts protocol initialization |
| `notifications/initialized` | Indicates initialization is complete |
| `tools/list` | Lists available tools |
| `tools/call` | Executes a tool |
| `resources/list` | Lists available resources |
| `resources/read` | Reads a resource |
| `prompts/list` | Lists available prompts |
| `prompts/get` | Retrieves a prompt |

## 7. Important Points

- MCP uses a client-server communication model.
- Communication begins with initialization.
- Clients can discover server capabilities.
- Servers expose tools, resources, and prompts.
- Tool execution uses the `tools/call` method.
- MCP uses JSON-RPC 2.0 messages.
- The AI application decides when to use available capabilities.
- External operations are performed by the MCP Server or the systems it connects to.

## 8. Key Takeaways

- MCP connects AI applications with external capabilities.
- The Host manages the overall application.
- The Client communicates with the Server.
- The Server exposes capabilities and processes requests.
- Initialization establishes the protocol session.
- Capability discovery helps clients understand what a server provides.
- Tool execution allows AI applications to interact with external systems.

## 9. Conclusion

MCP works by establishing a connection between an MCP Client and an MCP Server, discovering available capabilities, and exchanging structured requests and responses.

This allows AI applications to interact with external tools and data sources through a standardised protocol.

**Remember:** Connect → Initialize → Discover → Request → Execute → Return Result.
