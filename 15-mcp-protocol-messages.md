# 15. MCP Protocol Messages

## What Are MCP Protocol Messages?

MCP protocol messages are structured messages exchanged between an MCP client and an MCP server.

MCP uses **JSON-RPC 2.0** as its message format.

These messages allow clients and servers to communicate in a standard way when performing operations such as:

- Discovering available tools.
- Calling tools.
- Reading resources.
- Retrieving prompts.
- Sending notifications.
- Handling errors.
- Requesting additional input.

In simple words, protocol messages define **what information is sent, how it is structured, and how the receiver responds**.

---

## 1. What Is JSON-RPC 2.0?

JSON-RPC 2.0 is a lightweight remote procedure call protocol that uses JSON to exchange information between applications.

It allows one application to request an operation from another application.

For example:

Imagine an AI assistant wants to retrieve weather information.

1. The AI assistant sends a request to an MCP server.
2. The server receives the request.
3. The server executes the requested operation.
4. The server sends the result back.

MCP uses JSON-RPC 2.0 to structure this communication.

### Basic JSON-RPC Message

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list"
}
```

Important fields:

| Field | Purpose |
|---|---|
| `jsonrpc` | Specifies the JSON-RPC version |
| `id` | Identifies a request |
| `method` | Specifies the operation to perform |
| `params` | Contains optional input parameters |
| `result` | Contains a successful response |
| `error` | Contains error information |

MCP uses three main message types:

1. Requests
2. Responses
3. Notifications

---

## 2. Request Messages

A request message is sent when a client wants the server to perform an operation.

A request contains:

- A JSON-RPC version.
- A unique request ID.
- A method name.
- Optional parameters.

### Request Structure

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {}
}
```

### Example: Discover Available Tools

The client sends:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list"
}
```

This request asks the MCP server to return its available tools.

### Common MCP Request Methods

| Method | Purpose |
|---|---|
| `tools/list` | Discover available tools |
| `tools/call` | Execute a tool |
| `resources/list` | Discover available resources |
| `resources/read` | Read a resource |
| `prompts/list` | Discover available prompts |
| `prompts/get` | Retrieve a prompt |
| `server/discover` | Discover server capabilities and supported features in the newer protocol |

**Important:** A request must have an ID so the corresponding response can be matched to it. MCP request IDs must not be `null`.

---

## 3. Response Messages

A response message is sent by the server to answer a request.

A response contains the same ID as the original request.

There are two types of responses:

1. Successful responses
2. Error responses

### A. Successful Response

A successful response contains a `result` field.

Example:

The client sends:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list"
}
```

The server responds:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {
        "name": "get_weather",
        "description": "Get weather information"
      },
      {
        "name": "get_time",
        "description": "Get the current time"
      }
    ]
  }
}
```

The server returns two available tools.

Notice that the request ID is `1`, and the response ID is also `1`.

This allows the client to identify which request the response belongs to.

### B. Error Response

An error response is returned when a request cannot be processed successfully.

Example:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32601,
    "message": "Method not found"
  }
}
```

Important error fields:

| Field | Purpose |
|---|---|
| `code` | Identifies the error |
| `message` | Explains what went wrong |
| `data` | Optional additional error information |

---

## 4. Notification Messages

A notification is a one-way message sent without expecting a response.

Unlike requests, notifications do not contain an `id` field.

They are useful when the sender wants to inform the receiver about something without requesting an operation.

### Notification Structure

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/progress",
  "params": {
    "progress": 50,
    "total": 100
  }
}
```

This notification informs the receiver about the progress of an operation.

### Common Notification Examples

| Notification | Purpose |
|---|---|
| `notifications/progress` | Reports operation progress |
| `notifications/message` | Sends a log or informational message |
| `notifications/tools/list_changed` | Indicates that the available tools have changed |
| `notifications/resources/updated` | Indicates that a resource has changed |

**Important:** A notification must not contain an ID, and the receiver must not send a JSON-RPC response to it.

---

## 5. Difference Between Request, Response, and Notification

| Feature | Request | Response | Notification |
|---|---|---|---|
| Purpose | Ask for an operation | Return the operation result or error | Send information |
| ID | Required | Required for a valid request response | Not allowed |
| Method | Required | Not included | Required |
| Result | Not included | Used for success | Not included |
| Error | Not included | Used for failure | Not included |
| Requires a response | Yes | No | No |

### Easy Way to Remember

- **Request:** Please do something.
- **Response:** Here is the result.
- **Notification:** Something has happened.

---

## 6. How Request and Response Communication Works

Let's understand the communication process using a weather example.

An AI assistant wants to retrieve the weather in Bangalore.

### Step 1: Client Sends a Request

```json
{
  "jsonrpc": "2.0",
  "id": 10,
  "method": "tools/call",
  "params": {
    "name": "get_weather",
    "arguments": {
      "city": "Bangalore"
    }
  }
}
```

The client asks the MCP server to execute the `get_weather` tool.

### Step 2: Server Processes the Request

The server:

1. Receives the request.
2. Validates the method and arguments.
3. Executes the weather tool.
4. Collects the result.

### Step 3: Server Sends a Response

```json
{
  "jsonrpc": "2.0",
  "id": 10,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "The weather in Bangalore is 25°C."
      }
    ],
    "isError": false
  }
}
```

### Communication Diagram

```text
       AI CLIENT                 MCP SERVER
           |                          |
           |                          |
           |------ Request ---------->|
           |  tools/call              |
           |  id: 10                  |
           |                          |
           |                     Validate input
           |                          |
           |                     Execute tool
           |                          |
           |<----- Response ----------|
           |  id: 10                  |
           |  Weather result          |
           |                          |
           |                          |
```

The request and response IDs match, so the client knows which operation has completed.

---

## 7. Request IDs and Message Matching

Request IDs help clients match responses with their original requests.

Consider an AI assistant sending two requests:

```text
Request 1:
id = 101
method = tools/list

Request 2:
id = 102
method = resources/list
```

The server may process these requests independently.

It can return:

```text
Response:
id = 102
result = Available resources

Response:
id = 101
result = Available tools
```

Even if the responses arrive in a different order, the client can match them using their IDs.

### Important Rules

- Every request must contain an ID.
- Request IDs must not be `null`.
- An outstanding request ID must not be reused by the same sender.
- A response must use the corresponding request ID.
- Notifications do not contain IDs.

---

## 8. MCP Message Patterns

MCP defines interaction patterns that describe how messages work together.

The newer `2026-07-28` protocol defines three important patterns:

### A. Request and Response

This is the basic communication pattern.

The client sends a request, and the server returns either a successful result or an error.

Example:

```text
Client                 Server
  |                       |
  |------ Request ------->|
  |                       |
  |<----- Response -------|
  |                       |
```

Use cases:

- Discovering tools.
- Calling tools.
- Reading resources.
- Retrieving prompts.

### B. Multi Round-Trip Requests (MRTR)

Sometimes a server needs additional information from the client before it can complete an operation.

The newer protocol supports a multi-round-trip request pattern.

For example:

1. The client asks the server to perform an operation.
2. The server determines that additional user input is required.
3. The server returns an input-required result.
4. The client obtains the required input.
5. The client retries the operation with the supplied input response.
6. The server completes the operation.

Diagram:

```text
Client                  Server
  |                        |
  |------ Request -------->|
  |                        |
  |<-- Input Required -----|
  |                        |
  |  Collect user input    |
  |                        |
  |--- Request + Input --->|
  |                        |
  |<------ Result ---------|
  |                        |
```

This pattern is useful when an operation requires user clarification or approval.

### C. Subscribe and Notify

Sometimes a client wants to receive updates when something changes.

Instead of repeatedly asking the server for updates, the client can subscribe to notifications.

Example:

A client wants to know when the available tools change.

1. The client sends a subscription request.
2. The server establishes a notification stream.
3. The server sends updates when subscribed events occur.
4. The client receives those updates.

Diagram:

```text
Client                  Server
  |                        |
  |--- Subscribe Request ->|
  |                        |
  |<--- Subscription ------|
  |                        |
  |                        |
  |<--- Update Event ------|
  |                        |
  |<--- Update Event ------|
  |                        |
```

This is useful for:

- Tool changes.
- Resource updates.
- Other supported change notifications.

---

## 9. Protocol Metadata

MCP messages can contain additional metadata in the `_meta` field.

Metadata provides information needed to process requests correctly.

In the newer stateless protocol, important information is included in each request's metadata.

For example:

```json
{
  "jsonrpc": "2.0",
  "id": 20,
  "method": "tools/list",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        "name": "example-client",
        "version": "1.0.0"
      },
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

Important metadata fields:

| Field | Purpose |
|---|---|
| `protocolVersion` | Identifies the protocol version used by the request |
| `clientInfo` | Provides client implementation information |
| `clientCapabilities` | Describes supported client features |

The actual metadata keys use the `io.modelcontextprotocol/` prefix.

Metadata helps the server process requests without relying on information from an earlier request.

---

## 10. Common JSON-RPC Error Codes

JSON-RPC defines standard error codes.

| Error Code | Meaning | Explanation |
|---|---|---|
| `-32700` | Parse error | The JSON message cannot be parsed |
| `-32600` | Invalid Request | The message is not a valid request |
| `-32601` | Method Not Found | The requested method does not exist |
| `-32602` | Invalid Params | The supplied parameters are invalid |
| `-32603` | Internal Error | An internal JSON-RPC error occurred |

MCP also defines additional error codes for protocol-specific situations.

An application may define its own error codes when needed.

**Example:**

If a client requests a method that the server does not support, the server can return:

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "error": {
    "code": -32601,
    "message": "Method not found"
  }
}
```

---

## 11. Important Rules for MCP Messages

When implementing MCP, remember these rules:

1. MCP messages use JSON-RPC 2.0.
2. Messages must be UTF-8 encoded.
3. Requests must contain a valid ID.
4. Responses must match their corresponding request IDs.
5. Notifications must not contain IDs.
6. Notifications do not require responses.
7. A response must contain either a result or an error, not both.
8. Methods must follow the protocol's defined message structure.
9. Metadata must be included where required by the selected protocol version.
10. Transports are responsible for delivering messages correctly.

---

## 12. Key Takeaways

- MCP uses JSON-RPC 2.0 for structured communication.
- There are three main message types: requests, responses, and notifications.
- Requests initiate operations.
- Responses return successful results or errors.
- Notifications send one-way information.
- Request IDs help match responses with requests.
- MCP supports request-response, multi-round-trip, and subscribe-notify patterns.
- Metadata provides additional information needed to process requests.
- Error codes help identify communication and processing problems.

---

## 13. Interview Questions

**Q1. What is an MCP protocol message?**

An MCP protocol message is a structured JSON-RPC message exchanged between an MCP client and server.

**Q2. Which protocol does MCP use for message communication?**

MCP uses JSON-RPC 2.0.

**Q3. What are the three main types of MCP messages?**

Requests, responses, and notifications.

**Q4. What is a request message?**

A request message asks another component to perform an operation. It contains a method and a request ID.

**Q5. What is a response message?**

A response message returns the result or error of a previously received request.

**Q6. What is a notification?**

A notification is a one-way message that does not require a response.

**Q7. Why are request IDs important?**

They help identify requests and match responses with the correct requests.

**Q8. Can a notification contain an ID?**

No. Notifications must not contain an ID.

**Q9. What is the difference between a request and a notification?**

A request expects a response, whereas a notification does not.

**Q10. What is JSON-RPC?**

JSON-RPC is a lightweight protocol that allows applications to communicate by exchanging structured JSON messages.

**Q11. What happens when a requested method does not exist?**

The server can return a JSON-RPC error with code `-32601`, meaning Method Not Found.

**Q12. What is a multi-round-trip request?**

It is a communication pattern in which the server requires additional client input before completing an operation.

**Q13. What is the subscribe-and-notify pattern?**

It allows a client to subscribe to updates and receive notifications when relevant changes occur.

**Q14. What is the purpose of `_meta` in MCP?**

It carries additional metadata, such as protocol version and client capabilities, needed to process a request.

---

## 14. Further Reading

- [Official MCP Base Protocol](https://modelcontextprotocol.io/specification/2026-07-28/basic)
- [Official MCP Message Patterns](https://modelcontextprotocol.org/specification/2026-07-28/basic/patterns)
- [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification)
- [MCP Architecture](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)

---

## Next Topic

**16. MCP Development Environment**

File: `16-mcp-development-environment.md`
