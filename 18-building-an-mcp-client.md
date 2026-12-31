# 18. Building an MCP Client

## What Is an MCP Client?

An **MCP client** is a component that connects an AI application or host to an MCP server.

It allows applications to discover and use the functionality exposed by MCP servers.

An MCP client can:

- Connect to MCP servers.
- Discover available tools.
- Execute tools.
- Read resources.
- Retrieve prompts.
- Receive results from servers.
- Handle communication errors.

In simple words:

- **MCP server:** Provides tools and data.
- **MCP client:** Connects to the server and uses those tools and data.
- **MCP host:** The AI application that manages the client and provides the user interface and model integration.

In this topic, we will build an MCP client using Python and connect it to the calculator MCP server created in the previous topic.

---

## 1. What Are We Going to Build?

In the previous topic, we created a Calculator MCP Server with two tools:

1. `add_numbers`
2. `multiply_numbers`

Now we will create an MCP client that connects to this server.

Our client will:

1. Start the MCP server.
2. Connect through STDIO.
3. Discover available tools.
4. Call the addition tool.
5. Call the multiplication tool.
6. Display the results.

### Expected Architecture

```text
          PYTHON APPLICATION
                  |
                  v
              MCP CLIENT
                  |
                  | STDIO
                  |
                  v
              MCP SERVER
                  |
           -----------------
           |               |
           v               v
       add_numbers    multiply_numbers
           |               |
           v               v
        Addition      Multiplication
           |               |
           -----------------
                  |
                  v
             Return Results
                  |
                  v
              MCP CLIENT
                  |
                  v
           Display Results
```

---

## 2. Prerequisites

Before starting, make sure you have:

| Requirement | Purpose |
|---|---|
| Python 3.11+ | Run Python applications |
| VS Code | Write and manage code |
| uv | Manage Python dependencies |
| MCP Python SDK v2 | Build MCP clients and servers |
| Calculator MCP Server | Server that exposes calculator tools |

We will use the same project created in:

`17-building-your-first-mcp-server.md`

---

## 3. Understanding the MCP Python Client

The official MCP Python SDK v2 provides a high-level `Client` class.

We can import it using:

```python
from mcp import Client
```

The `Client` class makes it easier to connect to MCP servers.

It supports different connection methods:

| Connection method | Purpose |
|---|---|
| STDIO | Connect to a locally running server process |
| Streamable HTTP | Connect to a remote or HTTP-based server |
| Custom transport | Connect through a custom transport implementation |
| In-process | Connect directly to a server object, useful for testing |

For our first project, we will use STDIO.

### Why STDIO?

STDIO is useful when:

- The MCP server runs locally.
- The client launches the server as a subprocess.
- Both applications communicate through standard input and output.

We do not need to deploy a web server or configure an HTTP endpoint for this example.

---

## 4. Understanding the Client Workflow

Before writing code, understand the main steps.

### Step 1: Create Server Parameters

The client needs to know how to start the MCP server.

We provide:

- The executable command.
- The command arguments.
- The server's working directory, if required.
- Optional environment variables.

### Step 2: Connect to the Server

The client launches the server process and establishes STDIO communication.

### Step 3: Discover Tools

The client requests the list of tools exposed by the server.

### Step 4: Call Tools

The client sends a tool name and its arguments.

### Step 5: Receive Results

The server executes the requested Python function and returns the result.

### Workflow Diagram

```text
       Create Server Parameters
                 |
                 v
          Start MCP Server
                 |
                 v
          Connect MCP Client
                 |
                 v
           Discover Tools
                 |
                 v
             Call Tool
                 |
                 v
          Server Executes
             Function
                 |
                 v
          Receive Response
                 |
                 v
          Display Result
```

---

## 5. Create the Client File

Open the calculator MCP server project.

Your project should now look like this:

```text
calculator-mcp-server/
│
├── .venv/
│
├── server.py
│
├── client.py
│
├── pyproject.toml
│
├── uv.lock
│
└── README.md
```

We already created `server.py` in the previous topic.

Now create a new file:

`client.py`

We will write our client implementation inside this file.

---

## 6. Import the Required Modules

Open `client.py`.

First, import the required modules:

```python
import asyncio

from pathlib import Path
from mcp import Client, StdioServerParameters
```

Let's understand these imports.

| Import | Purpose |
|---|---|
| `asyncio` | Runs asynchronous Python operations |
| `Path` | Handles filesystem paths |
| `Client` | Creates an MCP client |
| `StdioServerParameters` | Defines how to launch a local MCP server |

### What Is Asynchronous Programming?

MCP communication often involves waiting for responses from another process or application.

Instead of blocking the entire program while waiting, asynchronous programming allows Python to manage these operations efficiently.

We use:

```python
async def main():
    pass
```

The `async` keyword defines an asynchronous function.

We execute it using:

```python
asyncio.run(main())
```

---

## 7. Configure the MCP Server Connection

Now we need to tell our client how to start the calculator server.

Add this code:

```python
server_params = StdioServerParameters(
    command="uv",
    args=["run", "python", "server.py"],
    cwd=str(Path(__file__).parent)
)
```

### Understanding the Parameters

**1. `command="uv"`**

Specifies the executable used to launch the server.

**2. `args=["run", "python", "server.py"]`**

These are the arguments passed to uv.

They execute:

```powershell
uv run python server.py
```

**3. `cwd`**

Specifies the working directory for the server process.

Here, `Path(__file__).parent` points to the directory containing `client.py`.

This helps the client locate `server.py` even when launched from another directory.

The `StdioServerParameters` object contains the information needed to launch the server as a subprocess.

---

## 8. Create the MCP Client

Now we will create our client.

Add the following code:

```python
async def main():

    async with Client(server_params) as client:

        print("Connected to MCP server!")
```

### Understanding the Code

**1. `async def main()`**

Defines the main asynchronous function.

**2. `Client(server_params)`**

Creates an MCP client using the server connection configuration.

**3. `async with`**

Manages the client connection lifecycle.

When the context is entered, the SDK connects to the server and negotiates the protocol version.

When the context exits, the connection is cleaned up.

**4. `as client`**

Stores the connected client instance in the `client` variable.

---

## 9. Discover Available Tools

After connecting, we need to discover which tools the server provides.

Add:

```python
tools = await client.list_tools()

print("\nAvailable Tools:")

for tool in tools:
    print(f"- {tool.name}: {tool.description}")
```

### Understanding the Code

**`client.list_tools()`**

Requests the available tools from the MCP server.

**`await`**

Waits for the asynchronous operation to finish.

**`tool.name`**

Returns the name of each available tool.

**`tool.description`**

Returns the tool's description.

### Expected Output

```text
Available Tools:

- add_numbers: Add two numbers and return the result.
- multiply_numbers: Multiply two numbers and return the result.
```

Now our client knows which tools are available.

---

## 10. Call the Addition Tool

Now let's execute the addition tool.

Add this code:

```python
result = await client.call_tool(
    "add_numbers",
    {
        "a": 10,
        "b": 20
    }
)

print("\nAddition Result:")
print(result.content)
```

### Understanding the Code

**1. `client.call_tool()`**

Calls a tool exposed by the MCP server.

**2. `"add_numbers"`**

Specifies the tool we want to execute.

**3. Arguments**

```python
{
    "a": 10,
    "b": 20
}
```

These values are passed to the server's Python function.

**4. `result.content`**

Contains the content returned by the tool.

Expected result:

```text
Addition Result:
[TextContent(type='text', text='30')]
```

The exact display format may vary depending on the SDK version and result representation.

---

## 11. Call the Multiplication Tool

Now let's execute the multiplication tool.

```python
result = await client.call_tool(
    "multiply_numbers",
    {
        "a": 5,
        "b": 4
    }
)

print("\nMultiplication Result:")
print(result.content)
```

Expected result:

```text
Multiplication Result:
[TextContent(type='text', text='20')]
```

The server receives the arguments, executes the multiplication function, and sends the result back.

---

## 12. Complete MCP Client Code

Let's combine everything into one file.

**File: `client.py`**

```python
import asyncio

from pathlib import Path
from mcp import Client, StdioServerParameters


# Configure MCP server connection
server_params = StdioServerParameters(
    command="uv",
    args=["run", "python", "server.py"],
    cwd=str(Path(__file__).parent)
)


async def main():

    # Connect to MCP server
    async with Client(server_params) as client:

        print("Connected to MCP server!")

        # Discover available tools
        tools = await client.list_tools()

        print("\nAvailable Tools:")

        for tool in tools:
            print(f"- {tool.name}: {tool.description}")

        # Call addition tool
        addition = await client.call_tool(
            "add_numbers",
            {
                "a": 10,
                "b": 20
            }
        )

        print("\nAddition Result:")
        print(addition.content)

        # Call multiplication tool
        multiplication = await client.call_tool(
            "multiply_numbers",
            {
                "a": 5,
                "b": 4
            }
        )

        print("\nMultiplication Result:")
        print(multiplication.content)


if __name__ == "__main__":
    asyncio.run(main())
```

This is our complete MCP client.

---

## 13. Run the MCP Client

Make sure:

- You are inside the `calculator-mcp-server` directory.
- `server.py` contains the calculator MCP server.
- `client.py` contains the client implementation.
- The MCP SDK is installed.

Run:

```powershell
uv run python client.py
```

The client automatically launches the server using STDIO.

You do not need to start `server.py` separately.

### Expected Output

```text
Connected to MCP server!

Available Tools:
- add_numbers: Add two numbers and return the result.
- multiply_numbers: Multiply two numbers and return the result.

Addition Result:
[TextContent(type='text', text='30')]

Multiplication Result:
[TextContent(type='text', text='20')]
```

If you receive the expected results, your MCP client is working.

---

## 14. Understanding the Communication Internally

Let's understand what happens when we execute the client.

### Step 1: Client Starts the Server

The client uses `StdioServerParameters` to launch `server.py`.

### Step 2: Connection Is Established

The client and server establish communication through STDIO.

The SDK automatically handles protocol compatibility.

### Step 3: Tool Discovery

The client requests the available tools.

The server returns:

- `add_numbers`
- `multiply_numbers`

### Step 4: Tool Execution

The client calls:

```python
await client.call_tool(
    "add_numbers",
    {"a": 10, "b": 20}
)
```

### Step 5: Server Executes the Function

The server runs:

```python
return a + b
```

### Step 6: Result Is Returned

The server sends the result through the MCP communication channel.

The client receives and displays it.

### Complete Communication Diagram

```text
          CLIENT APPLICATION
                  |
                  v
             MCP CLIENT
                  |
                  v
          Launch Server Process
                  |
                  v
              MCP SERVER
                  |
                  v
            Discover Tools
                  |
                  v
          add_numbers / multiply
                  |
                  v
             Call Tool
                  |
                  v
          Execute Python Logic
                  |
                  v
            Return Result
                  |
                  v
             MCP CLIENT
                  |
                  v
           Display Output
```

---

## 15. Understanding Different MCP Client Connections

Our example uses STDIO, but MCP clients can connect through other transports.

### A. STDIO Client

Used for local communication.

Example:

```python
from mcp import Client, StdioServerParameters

server_params = StdioServerParameters(
    command="uv",
    args=["run", "python", "server.py"]
)

async with Client(server_params) as client:
    tools = await client.list_tools()
```

The client launches the server process.

### B. Streamable HTTP Client

Used when the MCP server is available through an HTTP endpoint.

Example:

```python
from mcp import Client

async with Client("http://localhost:8000/mcp") as client:
    tools = await client.list_tools()

    print(tools)
```

Here, the client connects to the server through its Streamable HTTP endpoint.

The server must already be running and accessible at that URL.

### Comparison

| Feature | STDIO | Streamable HTTP |
|---|---|---|
| Communication | Local process streams | HTTP |
| Server execution | Client launches process | Server runs separately |
| Typical use | Local integrations | Remote integrations |
| Network required | No | Yes |
| Deployment | Local machine | Local or remote server |

---

## 16. Common Errors and Solutions

| Error | Possible Solution |
|---|---|
| `ModuleNotFoundError` | Install the MCP SDK |
| `FileNotFoundError` | Check the server file path |
| `uv is not recognized` | Install uv and check PATH |
| Server process exits | Run `server.py` independently to inspect errors |
| Tool not found | Check the tool name in `server.py` |
| Invalid arguments | Match the tool's argument names and types |
| Connection closed | Check the server process and transport |
| No output from tool | Inspect `result.content` and the server implementation |

**Important:** Never use ordinary `print()` statements for debugging inside a STDIO MCP server. Standard output is reserved for protocol messages. Use Python logging to standard error instead.

---

## 17. Best Practices

When developing MCP clients, follow these practices:

1. Use the official MCP SDK.
2. Use asynchronous programming for communication.
3. Manage connections using context managers.
4. Discover tools instead of assuming they exist.
5. Pass the correct tool arguments.
6. Handle connection errors.
7. Configure suitable timeouts for long-running operations.
8. Validate returned results before using them.
9. Avoid exposing sensitive information.
10. Close connections cleanly.

---

## 18. Key Takeaways

- An MCP client connects an application to an MCP server.
- The official Python SDK v2 provides the `Client` class.
- `StdioServerParameters` configures a local server process.
- `client.list_tools()` discovers available tools.
- `client.call_tool()` executes a server tool.
- `asyncio` manages asynchronous communication.
- STDIO is useful for local integrations.
- Streamable HTTP is useful for remote MCP connections.
- The client receives tool results from the server.

We have now built both an MCP server and an MCP client and connected them successfully.

---

## 19. Interview Questions

**Q1. What is an MCP client?**

An MCP client is a component that connects an application to an MCP server and allows it to discover and use the server's functionality.

**Q2. What is the difference between an MCP client and an MCP server?**

The server exposes tools, resources, and prompts, while the client connects to the server and uses those capabilities.

**Q3. Which class is used to create an MCP client in Python SDK v2?**

The `Client` class.

**Q4. What is `StdioServerParameters`?**

It defines the command, arguments, and optional environment configuration required to launch a local MCP server process.

**Q5. What does `client.list_tools()` do?**

It requests the list of tools available on the connected MCP server.

**Q6. What does `client.call_tool()` do?**

It sends a tool name and its arguments to the MCP server and returns the tool result.

**Q7. Why do we use `asyncio`?**

It allows Python to manage asynchronous communication without blocking the entire application while waiting for responses.

**Q8. What is the purpose of `async with Client(...)`?**

It manages the connection lifecycle and ensures that client resources are cleaned up when the context ends.

**Q9. Can an MCP client connect to multiple servers?**

Yes. An application can establish connections to multiple MCP servers and use their capabilities.

**Q10. What is the difference between STDIO and Streamable HTTP?**

STDIO is mainly used for local process communication, while Streamable HTTP allows communication with an MCP server through an HTTP endpoint.

**Q11. Does an MCP client automatically contain an LLM?**

No. An MCP client handles protocol communication. An AI host can integrate the client with an LLM to decide when to use available tools.

**Q12. Why is tool discovery important?**

It allows the client to understand which tools are available and what arguments they require before calling them.

---

## 20. Further Reading

- [Official MCP Python SDK](https://py.sdk.modelcontextprotocol.io/)
- [Official Client Documentation](https://py.sdk.modelcontextprotocol.io/v2/clients/client/)
- [Client API Reference](https://py.sdk.modelcontextprotocol.io/v2/api/mcp/client/client/Client/)
- [Client Transport Documentation](https://py.sdk.modelcontextprotocol.io/v2/clients/transports/)
- [STDIO Server Parameters](https://py.sdk.modelcontextprotocol.io/v2/api/mcp/client/stdio/StdioServerParameters/)
- [MCP Specification](https://modelcontextprotocol.io/specification/2026-07-28)

---

## Next Topic

**19. Connecting MCP with LLMs**

File: `19-connecting-mcp-with-llms.md`
