# 14. MCP Lifecycle

## What Is the MCP Lifecycle?

The **MCP lifecycle** describes how an MCP client and server communicate, manage requests, and end communication.

It defines how both sides handle protocol compatibility, supported features, normal message exchange, and connection termination.

The lifecycle depends on the MCP protocol version:

- **Older MCP protocol versions (up to `2025-11-25`):** Use an initialization handshake.
- **Newer MCP protocol version (`2026-07-28`):** Introduces a stateless model without the traditional initialization handshake.

Understanding both models is important because existing MCP implementations may still use the older lifecycle.

---

## 1. Why Is Lifecycle Management Important?

Lifecycle management helps MCP implementations:

- Establish compatible communication.
- Identify supported protocol features.
- Prevent unsupported operations.
- Manage requests and responses.
- Handle errors and timeouts.
- Terminate communication cleanly.

Without proper lifecycle management, clients and servers may attempt to use features that the other side does not support.

---

## 2. The Traditional MCP Lifecycle

In MCP versions up to `2025-11-25`, communication follows three main phases:

1. Initialization
2. Operation
3. Shutdown

### Lifecycle Diagram

```text
       MCP CLIENT                  MCP SERVER
           |                            |
           |                            |
           |------ initialize --------->|
           |                            |
           |<----- initialize result ---|
           |                            |
           |--- initialized notification>|
           |                            |
           |                            |
           |       OPERATION             |
           |                            |
           |------ tools/list --------->|
           |<----- available tools ------|
           |                            |
           |------ tools/call --------->|
           |<----- tool result ---------|
           |                            |
           |                            |
           |        SHUTDOWN            |
           |                            |
           |------ disconnect -------->|
           |                            |
           |       CONNECTION CLOSED    |
```

Let's understand each phase.

---

## 3. Initialization Phase

Initialization is the first communication phase in the traditional MCP lifecycle.

The client and server exchange information to establish a compatible connection.

During initialization, they:

- Negotiate the protocol version.
- Exchange supported capabilities.
- Share implementation information.
- Prepare for normal communication.

### Step 1: Client Sends an Initialize Request

The client sends an `initialize` request to the server.

Example:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {
      "roots": {
        "listChanged": true
      }
    },
    "clientInfo": {
      "name": "example-client",
      "version": "1.0.0"
    }
  }
}
```

Important fields:

| Field | Purpose |
|---|---|
| `jsonrpc` | Identifies the JSON-RPC version |
| `id` | Identifies the request |
| `method` | Specifies the operation |
| `protocolVersion` | Declares the client's supported protocol version |
| `capabilities` | Lists supported client features |
| `clientInfo` | Provides client implementation details |

### Step 2: Server Sends an Initialize Response

The server checks the requested protocol version and responds with its supported version, capabilities, and implementation information.

Example:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-11-25",
    "capabilities": {
      "tools": {
        "listChanged": true
      },
      "resources": {},
      "prompts": {}
    },
    "serverInfo": {
      "name": "example-server",
      "version": "1.0.0"
    }
  }
}
```

The server response contains:

- `protocolVersion`: The protocol version selected by the server.
- `capabilities`: The features supported by the server.
- `serverInfo`: Information about the server implementation.

If the server cannot use the requested version, it can respond with another version it supports.

The client must be able to support the version returned by the server. Otherwise, it should disconnect.

### Step 3: Client Sends Initialized Notification

After receiving a successful initialization response, the client sends:

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}
```

This notification tells the server that initialization is complete and the client is ready for normal communication.

**Important:** The `initialized` notification is not a request. It does not require a response.

---

## 4. Capability Negotiation

Capability negotiation happens during the traditional initialization phase.

A capability tells the other side which protocol features an implementation supports.

For example, an MCP server may support tools, resources, and prompts, while a client may support roots and sampling.

### Client Capabilities

| Capability | Purpose |
|---|---|
| `roots` | Allows the client to provide filesystem root information |
| `sampling` | Allows the server to request LLM-generated content from the client |
| `elicitation` | Supports requests for additional user information |
| `tasks` | Supports task-related protocol features |

### Server Capabilities

| Capability | Purpose |
|---|---|
| `tools` | Exposes callable tools |
| `resources` | Exposes readable resources |
| `prompts` | Provides reusable prompt templates |
| `logging` | Supports structured logging |
| `completions` | Supports argument completion |
| `tasks` | Supports task-related protocol features |

The exact capabilities depend on the implementation and protocol version.

**Important:** A client or server should only use features that were successfully negotiated.

---

## 5. Operation Phase

After initialization is complete, the client and server enter the operation phase.

This is where normal MCP communication happens.

The client can:

- Discover available tools.
- Call tools.
- Read resources.
- Retrieve prompts.
- Send requests supported by the negotiated capabilities.

The server can:

- Execute requested tools.
- Return resource contents.
- Provide prompt templates.
- Send notifications.
- Respond to client requests.

### Example: Discovering Tools

The client sends:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list"
}
```

The server responds with the available tools:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "name": "get_weather",
        "description": "Get the current weather",
        "inputSchema": {
          "type": "object",
          "properties": {
            "city": {
              "type": "string"
            }
          },
          "required": ["city"]
        }
      }
    ]
  }
}
```

### Example: Calling a Tool

The client requests execution of the `get_weather` tool:

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "get_weather",
    "arguments": {
      "city": "Bangalore"
    }
  }
}
```

The server executes the tool and returns its result.

The operation phase continues as long as communication is active.

---

## 6. Shutdown Phase

The shutdown phase ends communication between the client and server.

It helps prevent unnecessary processes and resources from remaining active.

In the traditional MCP lifecycle, there is no dedicated JSON-RPC shutdown method.

Instead, the underlying transport is used to close communication.

### Shutdown with STDIO

For STDIO transport, the client generally:

1. Closes its input stream to the server process.
2. Waits for the server process to exit.
3. Sends a termination signal if the process does not exit within a reasonable time.
4. Uses a stronger termination signal if necessary.

### Shutdown with HTTP

For HTTP-based transports, communication is terminated by closing the associated HTTP connection or connections.

---

## 7. The New Stateless MCP Lifecycle

The newer MCP specification, `2026-07-28`, introduces a stateless communication model.

Unlike the traditional lifecycle, this model removes the protocol-level initialization handshake.

That means there is no requirement for the traditional:

- `initialize` request
- `initialize` response
- `notifications/initialized` notification

Instead, each request carries the protocol information and client capabilities it needs in its `_meta` field.

### How It Works

```text
       MCP CLIENT                  MCP SERVER
           |                            |
           |                            |
           |------ MCP request -------->|
           |   Protocol version         |
           |   Client capabilities      |
           |   Client information       |
           |                            |
           |<----- MCP response --------|
           |   Result                   |
           |   Server information       |
           |                            |
           |                            |
           |------ Next request ------->|
           |                            |
           |<----- Next response -------|
           |                            |
```

Each request is independently processed using the protocol information supplied with it.

This reduces the need to maintain protocol-level session state between requests.

### Important Changes

| Traditional lifecycle | Stateless lifecycle |
|---|---|
| Uses an initialization handshake | No initialization handshake |
| Negotiates capabilities during initialization | Carries client capabilities in request metadata |
| Uses a protocol-level session model | Removes protocol-level sessions |
| Uses `notifications/initialized` | Does not require this notification |
| Communication depends on negotiated session state | Each request carries relevant protocol metadata |

**Note:** Stateless communication does not mean that every application must be completely stateless. An application can still maintain its own state using explicit identifiers or storage.

---

## 8. Request Timeouts and Error Handling

MCP implementations should handle situations where requests fail or take too long.

### Common Problems

| Problem | Explanation |
|---|---|
| Protocol version mismatch | Client and server cannot agree on a supported version |
| Unsupported capability | An implementation attempts to use an unavailable feature |
| Request timeout | A request does not receive a response within the expected time |
| Connection failure | The underlying transport stops working |
| Invalid request | The message does not follow the expected protocol structure |

### Why Are Timeouts Important?

Imagine an AI agent requests data from an external API through an MCP server.

If the API never responds, the agent may wait indefinitely.

A timeout helps the client stop waiting after a configured period.

Implementations should also support cancellation where appropriate and enforce a maximum timeout.

---

## 9. Real-World Example

Imagine an AI assistant connected to a database MCP server.

The assistant wants to retrieve customer information.

### Traditional Lifecycle

1. The client connects to the MCP server.
2. The client sends an `initialize` request.
3. The server returns its protocol version and capabilities.
4. The client sends `notifications/initialized`.
5. The client discovers available database tools.
6. The client calls a database tool.
7. The server executes the database query.
8. The server returns the result.
9. The client closes the connection when finished.

### Stateless Lifecycle

1. The client prepares a request with protocol metadata and client capabilities.
2. The client sends the request to the MCP server.
3. The server validates the request metadata.
4. The server executes the requested operation.
5. The server returns the result.
6. The client can send another independent request.

---

## 10. Key Takeaways

- MCP lifecycle defines how clients and servers manage communication.
- Traditional MCP versions use initialization, operation, and shutdown phases.
- The `initialize` request establishes protocol compatibility and exchanges capabilities.
- The `notifications/initialized` notification completes the traditional initialization handshake.
- The operation phase handles tools, resources, prompts, and other supported features.
- Traditional MCP shutdown uses the underlying transport.
- The `2026-07-28` specification introduces a stateless model without the traditional initialization handshake.
- Timeouts and error handling help make MCP communication reliable.

## 11. Interview Questions

**Q1. What is the MCP lifecycle?**

The MCP lifecycle describes how an MCP client and server establish communication, exchange messages, and terminate communication.

**Q2. What are the three phases of the traditional MCP lifecycle?**

1. Initialization
2. Operation
3. Shutdown

**Q3. What happens during initialization?**

The client and server exchange protocol versions, capabilities, and implementation information to establish compatibility.

**Q4. What is capability negotiation?**

Capability negotiation is the process of identifying which protocol features the client and server support.

**Q5. What is the purpose of `notifications/initialized`?**

It informs the server that the client has completed the traditional initialization phase and is ready for normal communication.

**Q6. Is `notifications/initialized` a request?**

No. It is a notification and does not require a response.

**Q7. What happens during the operation phase?**

The client and server exchange normal MCP messages, such as tool calls, resource requests, and prompt-related operations.

**Q8. Does MCP define a dedicated shutdown request?**

The traditional lifecycle does not define a dedicated JSON-RPC shutdown method. The underlying transport handles connection termination.

**Q9. What is capability negotiation used for?**

It prevents clients and servers from attempting to use features that the other side does not support.

**Q10. What changed in the newer stateless MCP lifecycle?**

The `2026-07-28` specification removes the traditional initialization handshake and protocol-level sessions. Protocol version and client capabilities are instead included in each request's metadata.

**Q11. Why are request timeouts important?**

They prevent clients from waiting indefinitely when a server or external service does not respond.

**Q12. Does stateless MCP mean an application cannot store data?**

No. It means the protocol does not require its traditional session state. Applications can still manage their own state using databases, storage, or explicit identifiers.

---

## 12. Further Reading

- [MCP Lifecycle Specification](https://modelcontextprotocol.io/specification/2026-07-28/basic/lifecycle)
- [MCP Specification Changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [MCP Architecture](https://modelcontextprotocol.io/docs/learn/architecture)

---

## Next Topic

**15. MCP Protocol Messages**

File: `15-mcp-protocol-messages.md`
