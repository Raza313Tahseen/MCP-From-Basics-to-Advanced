# 05. MCP Hosts, Clients, and Servers

## 1. Introduction

MCP architecture consists of three important components:

1. MCP Host
2. MCP Client
3. MCP Server

These components work together to allow AI applications to communicate with external tools, services, and data sources.

Understanding the difference between these three components is essential before building MCP applications.

## 2. What Is an MCP Host?

An **MCP Host** is the application that users interact with.

It manages the AI model, user interactions, and MCP client connections.

The Host acts as the main environment where MCP communication takes place.

### Responsibilities

- Manage user interactions.
- Coordinate AI model requests.
- Create and manage MCP clients.
- Control access to MCP servers.
- Manage the overall application experience.

### Examples

- Claude Desktop
- Visual Studio Code with MCP support
- Other MCP-compatible AI applications

## 3. What Is an MCP Client?

An **MCP Client** is a component inside an MCP Host that establishes and manages a connection with an MCP Server.

It handles communication between the Host and the Server using the MCP protocol.

Each MCP Client maintains a dedicated connection with a particular MCP Server.

### Responsibilities

- Establish connections with MCP servers.
- Exchange protocol messages.
- Discover available server capabilities.
- Send requests to MCP servers.
- Receive responses and notifications.
- Manage the communication lifecycle.

### Example

Suppose an AI application needs to access GitHub.

The MCP Client communicates with a GitHub MCP Server to discover and use its available capabilities.

## 4. What Is an MCP Server?

An **MCP Server** is a program that exposes capabilities to MCP Clients.

These capabilities can include tools, resources, and prompts.

An MCP Server can interact with external systems such as databases, file systems, APIs, and applications.

### Responsibilities

- Expose tools, resources, and prompts.
- Handle incoming client requests.
- Execute requested operations.
- Communicate with external systems.
- Return results to MCP Clients.

### Examples

- Filesystem MCP Server
- GitHub MCP Server
- Database MCP Server
- Search MCP Server

## 5. Difference Between Host, Client, and Server

| Component | Main Responsibility |
|---|---|
| MCP Host | Manages the AI application |
| MCP Client | Handles MCP communication |
| MCP Server | Provides external capabilities |

### Simple Explanation

Think about a restaurant:

- **Host:** The restaurant environment where the customer experience is managed.
- **Client:** The communication channel that passes requests.
- **Server:** The service provider that fulfils the requested operation.

This is only an analogy to understand their roles.

## 6. How They Work Together

Imagine a user asks an AI assistant:

"Find the latest issues in my GitHub repository."

The workflow:

1. The user sends a request to the MCP Host.
2. The Host coordinates the request with the AI model.
3. The AI application uses an MCP Client connected to a GitHub MCP Server.
4. The Client sends the appropriate request.
5. The GitHub MCP Server processes the request.
6. The Server communicates with GitHub when required.
7. The Server returns the result to the Client.
8. The Host makes the result available to the AI model.
9. The AI application presents the answer to the user.

## 7. Architecture Example

```text
                 USER
                   |
                   v
            +-------------+
            |  MCP HOST   |
            | AI App + LLM|
            +-------------+
                   |
                   v
            +-------------+
            | MCP CLIENT  |
            +-------------+
                   |
             MCP Protocol
                   |
                   v
            +-------------+
            | MCP SERVER  |
            | GitHub      |
            +-------------+
                   |
                   v
              GitHub API
                   |
                   v
             GitHub Data
```

## 8. Can One Host Connect to Multiple Servers?

Yes.

An MCP Host can manage multiple MCP Clients, and each Client can maintain a connection with a different MCP Server.

For example:

- Client 1 connects to a GitHub Server.
- Client 2 connects to a Database Server.
- Client 3 connects to a Filesystem Server.

This allows an AI application to use multiple external capabilities.

## 9. Important Points

- The Host is the application that manages the overall experience.
- The Client manages communication with an MCP Server.
- The Server exposes capabilities to the Client.
- The Host contains and manages MCP Clients.
- Each Client maintains a dedicated server connection.
- MCP Servers can be local or remote.
- MCP communication follows the Model Context Protocol.

## 10. Key Takeaways

- MCP Host, Client, and Server are the three main architectural components.
- They have different responsibilities.
- The Host manages the application.
- The Client manages protocol communication.
- The Server provides tools, resources, and prompts.
- Multiple MCP Servers can provide different capabilities to one Host.

**Remember:** Host manages the application, Client communicates with the Server, and Server provides the capabilities.
