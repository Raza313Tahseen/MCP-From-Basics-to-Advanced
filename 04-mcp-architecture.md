# 04. MCP Architecture

## 1. Introduction

MCP (Model Context Protocol) follows a **client-server architecture** that allows AI applications to communicate with external tools, data sources, and services.

It defines how different components connect, exchange messages, and share capabilities.

MCP architecture mainly consists of three components:

1. MCP Host
2. MCP Client
3. MCP Server

## 2. Main Components of MCP Architecture

### A. MCP Host

An MCP Host is the AI application that users interact with.

It manages the overall AI experience and coordinates connections with MCP clients.

**Examples:**
- Claude Desktop
- AI-powered IDEs
- Other MCP-compatible AI applications

**Responsibilities:**
- Manage user interactions.
- Coordinate AI model interactions.
- Manage MCP client connections.
- Control access to external capabilities.

### B. MCP Client

An MCP Client is a component inside the host application that establishes and manages a connection with an MCP server.

Each MCP client maintains a connection with a particular MCP server.

**Responsibilities:**
- Establish connections with MCP servers.
- Exchange MCP protocol messages.
- Discover server capabilities.
- Send requests and receive responses.
- Handle communication with the server.

### C. MCP Server

An MCP Server is a program that exposes capabilities to MCP clients.

These capabilities can include tools, resources, and prompts.

**Responsibilities:**
- Expose available capabilities.
- Handle client requests.
- Execute requested tool operations.
- Return results to the client.
- Communicate with external systems when required.

**Examples:**
- Filesystem MCP Server
- GitHub MCP Server
- Database MCP Server

## 3. MCP Architecture Diagram

```text
              USER
                |
                v
        +----------------+
        |    MCP HOST    |
        |                |
        |  AI Application|
        +----------------+
                |
                v
        +----------------+
        |   MCP CLIENT   |
        +----------------+
                |
          MCP Protocol
                |
                v
        +----------------+
        |   MCP SERVER   |
        +----------------+
                |
        +-------+--------+
        |       |        |
        v       v        v
      Tools  Resources  Prompts
                |
                v
       External Systems
       - Databases
       - APIs
       - File Systems
       - Services
```

## 4. How MCP Architecture Works

Let's understand the communication flow.

1. The user interacts with an AI application.
2. The MCP Host manages the user request.
3. The MCP Client connects to the required MCP Server.
4. The client and server exchange messages using the MCP protocol.
5. The server provides its available capabilities.
6. The AI application can request a tool operation when needed.
7. The MCP Server processes the request.
8. The result is returned to the client.
9. The host makes the result available to the AI model.
10. The AI application provides a response to the user.

## 5. One Host Can Connect to Multiple MCP Servers

An MCP Host can manage multiple MCP clients, with each client connecting to a different MCP server.

For example:

```text
                  MCP HOST
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      Client 1    Client 2    Client 3
          |           |           |
          v           v           v
      GitHub      Database    Filesystem
      Server       Server      Server
```

This architecture allows an AI application to access different capabilities through separate MCP servers.

## 6. MCP Communication

MCP uses **JSON-RPC 2.0** as its message format.

It supports different types of messages, including:

- Requests
- Responses
- Notifications

These messages allow MCP clients and servers to communicate in a structured way.

## 7. Important Architecture Concepts

- **Host:** The application that manages the AI experience.
- **Client:** The component that communicates with an MCP server.
- **Server:** The program that exposes capabilities.
- **Protocol:** The standard rules used for communication.
- **Capabilities:** The functionality provided by an MCP server.

## 8. Key Takeaways

- MCP follows a client-server architecture.
- Its three main components are Host, Client, and Server.
- The Host manages the overall AI application.
- The Client manages communication with an MCP Server.
- The Server exposes tools, resources, and prompts.
- One Host can connect to multiple MCP Servers.
- MCP uses JSON-RPC 2.0 for structured communication.

## 9. Conclusion

MCP architecture separates the AI application from external service integrations.

The Host manages the application, the Client handles protocol communication, and the Server provides external capabilities.

**Remember:** Host manages, Client communicates, and Server provides capabilities.
