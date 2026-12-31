# 17. Building Your First MCP Server

## What Is an MCP Server?

An **MCP server** is a program that exposes tools, resources, and prompts to AI applications through the Model Context Protocol.

It allows AI applications to interact with external functionality and data in a standardized way.

For example, an MCP server can provide:

- Calculator functionality.
- Weather information.
- Database operations.
- File access.
- External API integrations.
- Business application functionality.

Instead of writing separate integrations for every AI application, we can build one MCP server and allow compatible clients to connect to it.

In this topic, we will build our first MCP server using Python.

---

## 1. What Are We Going to Build?

We will create a simple **Calculator MCP Server**.

Our server will expose two tools:

1. `add_numbers` – Adds two numbers.
2. `multiply_numbers` – Multiplies two numbers.

### Expected Workflow

```text
        AI APPLICATION
              |
              |
         MCP CLIENT
              |
              |
        MCP SERVER
              |
       ----------------
       |              |
       v              v
  add_numbers    multiply_numbers
       |              |
       v              v
   Calculate       Calculate
       |              |
       ----------------
              |
              v
         Return Result
```

The MCP server provides the tools, while the client discovers and calls them.

---

## 2. Prerequisites

Before starting, make sure you have:

| Requirement | Purpose |
|---|---|
| Python 3.11+ | Run Python code |
| VS Code | Write code |
| uv | Manage Python projects |
| MCP Python SDK v2 | Build the MCP server |
| Terminal / PowerShell | Execute commands |

If you completed the previous topic, your development environment should already be ready.

Official resources:

- [MCP Python SDK](https://py.sdk.modelcontextprotocol.io/)
- [uv Documentation](https://docs.astral.sh/uv/)
- [VS Code](https://code.visualstudio.com/)

**Important:** This tutorial uses the official MCP Python SDK v2, where the server class is named `MCPServer`. Older tutorials may use `FastMCP` from the v1 SDK.

---

## 3. Create the Project

Open PowerShell in VS Code.

### Step 1: Create a project

```powershell
uv init calculator-mcp-server
```

### Step 2: Enter the project directory

```powershell
cd calculator-mcp-server
```

### Step 3: Create a virtual environment

```powershell
uv venv
```

### Step 4: Install the MCP SDK

```powershell
uv add "mcp[cli]"
```

### Step 5: Open the project

```powershell
code .
```

Your project is now ready for development.

---

## 4. Create the Project Structure

Create a Python file named `server.py`.

Your project should look like this:

```text
calculator-mcp-server/
│
├── .venv/
│
├── server.py
│
├── pyproject.toml
│
├── uv.lock
│
└── README.md
```

We will write our MCP server implementation inside `server.py`.

---

## 5. Import the Required Module

Open `server.py`.

First, import the MCP server class:

```python
from mcp.server import MCPServer
```

The `MCPServer` class provides the functionality required to create an MCP server.

Now create the server instance:

```python
mcp = MCPServer("calculator-server")
```

Here:

- `MCPServer` is the server class.
- `calculator-server` is the name of our MCP server.
- `mcp` is the server instance.

This instance will manage the tools we register.

---

## 6. Create Your First MCP Tool

Now let's create our first tool.

We will create a function that adds two numbers.

```python
@mcp.tool()
def add_numbers(a: int, b: int) -> int:
    """Add two numbers and return the result."""
    return a + b
```

### Understanding the Code

**1. `@mcp.tool()`**

This decorator registers the Python function as an MCP tool.

**2. `add_numbers`**

This is the tool name that the MCP client can discover and call.

**3. `a: int, b: int`**

These are the input arguments.

**4. `-> int`**

This indicates that the function returns an integer.

**5. Docstring**

The docstring explains what the tool does. It helps clients understand the tool's purpose.

**6. `return a + b`**

This performs the actual addition.

### Example

Input:

```text
a = 10
b = 20
```

Output:

```text
30
```

The MCP SDK uses the function's type hints and documentation to generate the tool definition.

---

## 7. Create Another MCP Tool

Now let's create a multiplication tool.

```python
@mcp.tool()
def multiply_numbers(a: int, b: int) -> int:
    """Multiply two numbers and return the result."""
    return a * b
```

This tool accepts two integers and returns their product.

Example:

```text
a = 5
b = 4
```

Output:

```text
20
```

Now our server has two registered tools.

---

## 8. Complete MCP Server Code

Let's combine everything into one file.

**File: `server.py`**

```python
from mcp.server import MCPServer

# Create MCP server
mcp = MCPServer("calculator-server")


# Addition tool
@mcp.tool()
def add_numbers(a: int, b: int) -> int:
    """Add two numbers and return the result."""
    return a + b


# Multiplication tool
@mcp.tool()
def multiply_numbers(a: int, b: int) -> int:
    """Multiply two numbers and return the result."""
    return a * b


# Start MCP server
if __name__ == "__main__":
    mcp.run()
```

This is our complete first MCP server.

### What Happens When We Run It?

1. Python imports the MCP SDK.
2. An MCP server instance is created.
3. The addition tool is registered.
4. The multiplication tool is registered.
5. The server starts using its default STDIO transport.

The server is now ready to communicate with an MCP client.

---

## 9. Run Your MCP Server

Open the VS Code terminal.

Make sure you are inside the project directory.

Run:

```powershell
uv run python server.py
```

The server starts and waits for MCP communication through STDIO.

**Important:** STDIO is a communication transport, not a normal web server. The server waits for a compatible MCP client to launch and communicate with it.

Do not expect a browser page to open.

Also, avoid adding ordinary `print()` debugging statements to STDIO server code. Standard output is used for protocol communication. Use logging to standard error instead.

---

## 10. Test Your MCP Server Using MCP Inspector

Now we will test our server using MCP Inspector.

MCP Inspector is a graphical tool that helps developers inspect and test MCP servers.

### Step 1: Open a new terminal

Keep your existing terminal available.

Open another terminal in the same project directory.

### Step 2: Start MCP Inspector

Run:

```powershell
npx -y @modelcontextprotocol/inspector uv run python server.py
```

This command starts MCP Inspector and launches the MCP server through the configured STDIO transport.

If Node.js is not installed, install it from:

[Node.js Official Website](https://nodejs.org/)

### Step 3: Open the Inspector

The terminal will display a local URL for MCP Inspector.

Open that URL in your browser.

### Step 4: Connect to the Server

Connect to the running calculator server using the Inspector interface.

### Step 5: Discover Available Tools

Open the Tools section.

You should see:

```text
add_numbers
multiply_numbers
```

These are the two tools registered in our MCP server.

### Step 6: Test Addition

Select `add_numbers`.

Provide:

```json
{
  "a": 10,
  "b": 20
}
```

Expected result:

```text
30
```

### Step 7: Test Multiplication

Select `multiply_numbers`.

Provide:

```json
{
  "a": 5,
  "b": 4
}
```

Expected result:

```text
20
```

If both tools return the correct results, your first MCP server is working.

---

## 11. How Does the MCP Server Work Internally?

Let's understand the complete workflow.

### Step 1: Server Creation

```python
mcp = MCPServer("calculator-server")
```

This creates an MCP server instance.

### Step 2: Tool Registration

```python
@mcp.tool()
def add_numbers(a: int, b: int) -> int:
    return a + b
```

The SDK registers the function as an available MCP tool.

### Step 3: Client Connection

An MCP client launches the server and communicates with it through STDIO.

### Step 4: Tool Discovery

The client sends a tool discovery request.

The server returns its registered tools and their input schemas.

### Step 5: Tool Execution

The client sends a tool call request containing the tool name and arguments.

### Step 6: Result Returned

The server executes the Python function and returns the result to the client.

### Complete Workflow

```text
       MCP CLIENT
            |
            |
       Connect to Server
            |
            v
       MCP SERVER
            |
            v
       Discover Tools
            |
            v
      add_numbers
    multiply_numbers
            |
            v
       Call a Tool
            |
            v
      Execute Python
         Function
            |
            v
       Return Result
            |
            v
        MCP CLIENT
```

---

## 12. Important Concepts Used in This Project

| Concept | Explanation |
|---|---|
| `MCPServer` | Creates an MCP server |
| `@mcp.tool()` | Registers a function as an MCP tool |
| Type hints | Define expected input and output types |
| Docstrings | Describe tool functionality |
| STDIO | Allows local process communication |
| MCP Inspector | Tests and inspects MCP servers |
| `mcp.run()` | Starts the server |

---

## 13. Common Errors and Solutions

| Error | Possible Solution |
|---|---|
| `ModuleNotFoundError: No module named 'mcp'` | Install the SDK using `uv add "mcp[cli]"` |
| `ImportError: cannot import name 'MCPServer'` | Check that you installed the official SDK v2 |
| `npx is not recognized` | Install Node.js and restart the terminal |
| Server does not connect | Check the Inspector command and server file path |
| Tool does not appear | Check the `@mcp.tool()` decorator |
| Invalid arguments | Check the tool's parameter names and types |
| Unexpected output | Check the Python function logic |

---

## 14. Best Practices

When building MCP servers, follow these practices:

1. Give each tool a clear and meaningful name.
2. Write descriptive docstrings.
3. Use proper Python type hints.
4. Validate input values.
5. Handle errors appropriately.
6. Avoid exposing sensitive information.
7. Do not hardcode API keys.
8. Keep tool responsibilities focused.
9. Test every tool before connecting it to an AI application.
10. Use structured output when returning complex data.

---

## 15. Key Takeaways

- An MCP server exposes functionality through the Model Context Protocol.
- The official Python SDK v2 provides the `MCPServer` class.
- The `@mcp.tool()` decorator registers Python functions as MCP tools.
- Type hints help generate input schemas.
- Docstrings describe tool functionality.
- STDIO is useful for local MCP server communication.
- MCP Inspector helps test and debug servers.
- A compatible MCP client can discover and execute the tools exposed by the server.

We successfully created a calculator MCP server with two working tools.

---

## 16. Interview Questions

**Q1. What is an MCP server?**

An MCP server is a program that exposes tools, resources, and prompts to compatible AI applications through the Model Context Protocol.

**Q2. Which Python SDK are we using?**

We are using the official MCP Python SDK v2.

**Q3. What is `MCPServer`?**

`MCPServer` is the high-level server class provided by the official Python SDK v2.

**Q4. What is the purpose of `@mcp.tool()`?**

It registers a Python function as an MCP tool that clients can discover and call.

**Q5. Why are type hints important in MCP tools?**

They help the SDK generate input schemas and validate arguments.

**Q6. What is the purpose of a tool docstring?**

It explains what the tool does and helps AI applications understand when to use it.

**Q7. What is STDIO transport?**

STDIO is a local communication mechanism that uses standard input and standard output to exchange MCP messages between processes.

**Q8. What is MCP Inspector?**

It is a graphical tool used to connect to MCP servers, discover tools, execute them, and inspect results.

**Q9. Can one MCP server expose multiple tools?**

Yes. An MCP server can expose multiple tools, resources, and prompts.

**Q10. Does creating an MCP server automatically connect it to an LLM?**

No. An MCP server exposes functionality, but an MCP-compatible client or host is needed to connect it to an AI application.

---

## 17. Further Reading

- [Official MCP Python SDK](https://py.sdk.modelcontextprotocol.io/)
- [MCP Server Documentation](https://py.sdk.modelcontextprotocol.io/)
- [MCP Inspector Documentation](https://modelcontextprotocol.io/docs/tools/inspector)
- [MCP Tools Specification](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [uv Documentation](https://docs.astral.sh/uv/)

---

## Next Topic

**18. Building an MCP Client**

File: `18-building-an-mcp-client.md`
