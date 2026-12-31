# 13. MCP Transports

## 1. What Are MCP Transports?

In Model Context Protocol (MCP), a **transport** is the communication mechanism that allows an MCP client and an MCP server to exchange messages.

MCP uses JSON-RPC messages to communicate. A transport defines how those messages are delivered between the client and server.

In simple words:

- MCP defines what messages are exchanged.
- The transport defines how those messages travel.
- The client and server use the transport to communicate.

MCP currently defines two standard transports:

1. **stdio**
2. **Streamable HTTP**

## 2. Why Do We Need Transports?

An MCP client and server may run:

- On the same computer.
- As separate processes.
- On different computers.
- In local or remote environments.

They need a reliable way to exchange requests, responses, and notifications.

For example, consider an AI assistant that needs to access a local file system.

1. The AI assistant connects to an MCP client.
2. The client communicates with a file-system MCP server.
3. The server receives a request.
4. The server performs the requested operation.
5. The result is returned to the client.

The transport makes this communication possible.

## 3. Types of MCP Transports

### A. stdio Transport

**stdio** stands for Standard Input and Standard Output.

It allows an MCP client to communicate with an MCP server through the operating system's standard input and output streams.

In this transport:

- The MCP client launches the server as a subprocess.
- The client sends messages through the server's `stdin`.
- The server sends responses through its `stdout`.
- Messages are exchanged as newline-delimited JSON-RPC messages.
- The server can use `stderr` for logging.

**Example:**

Suppose an AI assistant needs to access files on your computer.

The client starts a local file-system MCP server and communicates with it using stdio.

```text
        AI Application
              |
              v
         MCP Client
              |
              | stdin / stdout
              |
              v
      File System MCP Server
              |
              v
        Local File System
```

**Important rules:**

- Each message must be a valid JSON-RPC message.
- Messages are separated by newline characters.
- The server must not print ordinary logs or debugging messages to `stdout`.
- Logging should go to `stderr`.

**Advantages:**

- Simple communication mechanism.
- No HTTP server or network port is required.
- Useful for local MCP servers.
- Easy to configure for desktop AI applications.

**Limitations:**

- The client generally needs to launch and manage the server process.
- It is not designed for direct communication with remote servers.
- Process management is important.

**Common use cases:**

- Local file-system access.
- Local database access.
- Development tools.
- Desktop AI assistants.

### B. Streamable HTTP Transport

Streamable HTTP allows an MCP client to communicate with an MCP server through HTTP.

Unlike stdio, the server runs as an independent service and can handle multiple client connections.

The client sends JSON-RPC messages to an MCP endpoint using HTTP POST requests.

For example:

```text
https://example.com/mcp
```

The server can return:

- A single JSON response.
- A Server-Sent Events (SSE) stream containing multiple messages related to the request.

**Example:**

Suppose an AI application needs to access a remote database through an MCP server.

```text
          AI Application
                |
                v
           MCP Client
                |
                | HTTP POST
                |
                v
        Remote MCP Server
                |
                v
           Database
```

**How it works:**

1. The MCP server runs independently as an HTTP service.
2. The client connects to the server's MCP endpoint.
3. The client sends a JSON-RPC message using HTTP POST.
4. The server processes the request.
5. The server returns a JSON response or an SSE stream.
6. The client processes the result.

**Advantages:**

- Supports remote communication.
- Allows multiple clients to connect to a server.
- Works with standard HTTP infrastructure.
- Supports streaming responses.

**Limitations:**

- Requires an HTTP server and network connectivity.
- Requires proper authentication and security.
- Network failures and HTTP errors must be handled.

**Common use cases:**

- Remote database access.
- Cloud-hosted MCP servers.
- Enterprise AI applications.
- Applications connecting to external services.

## 4. What Is Server-Sent Events (SSE)?

Server-Sent Events (SSE) is a web technology that allows a server to send a continuous stream of events to a client over an HTTP connection.

In MCP Streamable HTTP, the server can use SSE to deliver multiple messages related to a request.

For example, an AI application might request a long-running operation. The server can send intermediate updates before returning the final response.

```text
       MCP Client
            |
            | HTTP POST
            v
       MCP Server
            |
            | SSE Stream
            |
            v
       MCP Client

       Event 1: Processing started
       Event 2: Processing update
       Event 3: Final result
```

**Important:** SSE is a streaming mechanism used by Streamable HTTP. It is not a separate standard MCP transport.

## 5. stdio vs Streamable HTTP

| Feature | stdio | Streamable HTTP |
|---|---|---|
| Communication | Standard input/output | HTTP |
| Server execution | Client-launched subprocess | Independent service |
| Environment | Local | Local or remote |
| Network required | No | Yes |
| Multiple clients | Usually process-specific | Supports multiple clients |
| Streaming | Message-based communication | JSON or SSE responses |
| Common use | Desktop applications | Remote applications |

## 6. What Happened to HTTP+SSE?

Earlier MCP implementations used an HTTP+SSE transport.

Streamable HTTP was introduced in the MCP protocol version `2025-03-26` as its replacement.

You may still find older tutorials and projects using HTTP+SSE. This is useful to understand when working with legacy MCP servers.

For new implementations, prefer the current standard transports:

- stdio
- Streamable HTTP

Always check the protocol version supported by the client and server when working with older implementations.

## 7. Transport Security

Transport security is important because MCP servers may access files, databases, APIs, and other resources.

For Streamable HTTP, important security practices include:

- Validate incoming `Origin` headers to protect against DNS rebinding attacks.
- Use proper authentication.
- Use HTTPS for communication over untrusted networks.
- Restrict access to sensitive tools and resources.
- When running a local HTTP server, bind to `127.0.0.1` instead of exposing it on all network interfaces unless wider access is intentionally required.

For stdio:

- Run servers with appropriate operating-system permissions.
- Avoid exposing sensitive information in logs.
- Validate input received from the client.

## 8. Which Transport Should You Choose?

Choose **stdio** when:

- The MCP server runs locally.
- The client can launch the server process.
- You are building a desktop AI assistant.
- You need local access to files or databases.

Choose **Streamable HTTP** when:

- The MCP server runs remotely.
- Multiple clients need to access the same service.
- You are building a web-based or cloud-based AI application.
- You need HTTP-based communication.

The right choice depends on where your MCP server runs and how your application needs to communicate with it.

## 9. Key Takeaways

- A transport defines how MCP clients and servers exchange messages.
- MCP uses JSON-RPC for message communication.
- stdio uses standard input and output streams.
- Streamable HTTP uses HTTP POST requests and can return JSON or SSE streams.
- SSE supports streaming messages from the server.
- HTTP+SSE is an older transport that has been replaced by Streamable HTTP.
- Security is important for both local and remote MCP servers.

## 10. Further Reading

- [MCP Transport Specification](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)
- [stdio Transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio)
- [Streamable HTTP Transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)

---

**Next Topic:** 14. MCP Lifecycle
