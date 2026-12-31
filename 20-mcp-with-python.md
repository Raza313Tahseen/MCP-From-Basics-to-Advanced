# 20. MCP with Python

## 1. Introduction

Python is one of the most popular programming languages for building AI applications, machine learning systems, automation tools, and backend services.

Model Context Protocol (MCP) provides a standardized way for Python applications to communicate with external tools and data sources.

Using Python, we can:

- Build MCP servers.
- Build MCP clients.
- Create custom MCP tools.
- Expose resources and prompts.
- Connect databases and external APIs.
- Integrate MCP into AI applications.
- Build reusable AI-powered workflows.

In this topic, we will understand how to work with MCP using Python and build practical examples.

## 2. What Is the MCP Python SDK?

The MCP Python SDK is the official Python library for implementing Model Context Protocol.

It provides the functionality needed to create MCP servers and clients without manually implementing the entire protocol.

The SDK supports:

- Server development.
- Client development.
- Tool registration.
- Resource registration.
- Prompt registration.
- STDIO transport.
- Streamable HTTP transport.
- Authentication and authorization.
- Testing and debugging.

The current stable SDK is **v2**.

Official documentation: https://py.sdk.modelcontextprotocol.io/

GitHub repository: https://github.com/modelcontextprotocol/python-sdk

## 3. Prerequisites

Before working with MCP in Python, you should understand:

1. Basic Python programming.
2. Functions and decorators.
3. Type hints.
4. Async and await.
5. JSON data.
6. APIs and client-server architecture.
7. Basic understanding of MCP architecture.

You should also have Python 3.11 or newer installed.

Check your Python version:

```bash
python --version
```

## 4. Setting Up the Python Environment

Let's create a Python project for MCP development.

### Step 1: Create a project folder

```bash
mkdir mcp-python-project
cd mcp-python-project
```

### Step 2: Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### Step 3: Install the MCP SDK

Using pip:

```bash
pip install "mcp[cli]"
```

Alternatively, if you use uv:

```bash
uv init
uv add "mcp[cli]"
```

The `cli` extra provides development commands such as `mcp dev` and `mcp run`.

### Step 4: Verify installation

```bash
python -c "import mcp; print('MCP SDK installed successfully')"
```

Your environment is now ready for MCP development.

## 5. Understanding the MCP Python SDK Structure

The SDK provides different components for server and client development.

| Component | Purpose |
|---|---|
| `MCPServer` | Creates an MCP server. |
| `Client` | Connects to an MCP server. |
| `@mcp.tool()` | Registers a tool. |
| `@mcp.resource()` | Registers a resource. |
| `@mcp.prompt()` | Registers a prompt. |
| `StdioServerParameters` | Configures a local STDIO server process. |

Example import:

```python
from mcp.server import MCPServer
from mcp import Client
```

The server and client are separate parts of an MCP application.

## 6. Building an MCP Server Using Python

Let's create a simple calculator MCP server.

This server will provide two tools:

- Add two numbers.
- Multiply two numbers.

### Step 1: Create a Python file

Create:

```text
server.py
```

### Step 2: Import MCPServer

```python
from mcp.server import MCPServer
```

### Step 3: Create the server

```python
mcp = MCPServer("Calculator Server")
```

This creates an MCP server named `Calculator Server`.

### Step 4: Create the addition tool

```python
@mcp.tool()
def add_numbers(a: float, b: float) -> float:
    """Add two numbers."""
    return a + b
```

Explanation:

- `@mcp.tool()` registers the function as an MCP tool.
- `a` and `b` are input parameters.
- `float` defines their expected types.
- The docstring describes the tool.
- The function returns the addition result.

### Step 5: Create the multiplication tool

```python
@mcp.tool()
def multiply_numbers(a: float, b: float) -> float:
    """Multiply two numbers."""
    return a * b
```

### Step 6: Complete the server

Your complete `server.py` should look like this:

```python
from mcp.server import MCPServer

mcp = MCPServer("Calculator Server")


@mcp.tool()
def add_numbers(a: float, b: float) -> float:
    """Add two numbers."""
    return a + b


@mcp.tool()
def multiply_numbers(a: float, b: float) -> float:
    """Multiply two numbers."""
    return a * b
```

### Step 7: Run the server

For development, run:

```bash
uv run mcp dev server.py
```

This starts the development workflow and opens MCP Inspector when its requirements are available.

You can also run the server directly over STDIO:

```bash
uv run mcp run server.py
```

The server is now ready to be connected to an MCP client.

## 7. Understanding Python Decorators in MCP

Decorators are an important part of the MCP Python SDK.

A decorator modifies or registers a function without requiring you to manually implement the registration process.

For example:

```python
@mcp.tool()
def greet(name: str) -> str:
    """Greet a person."""
    return f"Hello, {name}!"
```

Here, `@mcp.tool()` registers the function as an MCP tool.

The SDK uses the function's:

- Name.
- Description.
- Parameter names.
- Type hints.
- Return value.

It can generate the appropriate tool schema from this information.

This makes MCP server development easier.

## 8. Creating MCP Resources Using Python

Tools allow applications to perform operations.

Resources provide data that an MCP client can retrieve.

Let's create a simple greeting resource.

```python
@mcp.resource("greeting://{name}")
def greeting(name: str) -> str:
    """Return a greeting for the given name."""
    return f"Hello, {name}!"
```

Explanation:

- `@mcp.resource()` registers a resource.
- `greeting://{name}` defines a resource URI template.
- `name` is a dynamic value.
- The function returns the resource content.

Example URI:

```text
greeting://Tahseen
```

Possible returned content:

```text
Hello, Tahseen!
```

Resources are useful when an application needs to retrieve information from files, databases, or other data sources.

## 9. Creating MCP Prompts Using Python

Prompts allow MCP servers to provide reusable instructions.

Example:

```python
@mcp.prompt()
def summarize_text(text: str) -> str:
    """Create instructions for summarizing text."""
    return f"""
    Summarize the following text.
    Include the main points and important information.

    Text:
    {text}
    """
```

The host application can retrieve this prompt and provide it to an LLM.

Remember:

- Tools perform operations.
- Resources provide data.
- Prompts provide reusable instructions.

## 10. Building an MCP Client Using Python

Now let's create a Python client to communicate with our calculator server.

The official Python SDK v2 provides a high-level `Client` class.

### Step 1: Create a client file

Create:

```text
client.py
```

### Step 2: Import required modules

```python
import asyncio
from pathlib import Path

from mcp import Client, StdioServerParameters
```

### Step 3: Configure the server connection

```python
server_params = StdioServerParameters(
    command="uv",
    args=["run", "python", "server.py"],
    cwd=str(Path(__file__).parent)
)
```

This configuration tells the client how to launch the local server.

### Step 4: Connect to the server

```python
async def main():

    async with Client(server_params) as client:

        print("Connected to MCP server!")
```

The `async with` block manages the connection lifecycle.

### Step 5: Discover available tools

```python
tools = await client.list_tools()

for tool in tools:
    print(tool.name)
    print(tool.description)
```

This retrieves the available tools from the server.

### Step 6: Call the addition tool

```python
result = await client.call_tool(
    "add_numbers",
    {
        "a": 10,
        "b": 20
    }
)

print(result.content)
```

### Step 7: Call the multiplication tool

```python
result = await client.call_tool(
    "multiply_numbers",
    {
        "a": 5,
        "b": 4
    }
)

print(result.content)
```

### Step 8: Complete the client

Your complete `client.py`:

```python
import asyncio
from pathlib import Path

from mcp import Client, StdioServerParameters


server_params = StdioServerParameters(
    command="uv",
    args=["run", "python", "server.py"],
    cwd=str(Path(__file__).parent)
)


async def main():

    async with Client(server_params) as client:

        print("Connected to MCP server!")

        tools = await client.list_tools()

        print("\nAvailable Tools:")

        for tool in tools:
            print(f"- {tool.name}: {tool.description}")

        addition = await client.call_tool(
            "add_numbers",
            {"a": 10, "b": 20}
        )

        print("\nAddition Result:")
        print(addition.content)

        multiplication = await client.call_tool(
            "multiply_numbers",
            {"a": 5, "b": 4}
        )

        print("\nMultiplication Result:")
        print(multiplication.content)


if __name__ == "__main__":
    asyncio.run(main())
```

### Expected output

```text
Connected to MCP server!

Available Tools:
- add_numbers: Add two numbers.
- multiply_numbers: Multiply two numbers.

Addition Result:
[TextContent(text='30', ...)]

Multiplication Result:
[TextContent(text='20', ...)]
```

The exact representation of the returned content may vary by SDK version and result type.

## 11. Understanding Async and Await in MCP

You will notice that the MCP client uses:

```python
async def main():
```

And:

```python
await client.list_tools()
```

This is because MCP client operations are asynchronous.

### What is asynchronous programming?

Asynchronous programming allows a program to perform other work while waiting for an operation to complete.

For example, connecting to a remote MCP server may take some time.

Instead of blocking the entire application, asynchronous code allows the application to manage other tasks while waiting.

### Important Python keywords

| Keyword | Meaning |
|---|---|
| `async` | Defines an asynchronous function. |
| `await` | Waits for an asynchronous operation. |
| `asyncio` | Python's asynchronous programming library. |
| `async with` | Manages an asynchronous context. |

Example:

```python
async def fetch_data():
    result = await some_async_operation()
    return result
```

Understanding asynchronous programming is important when building MCP clients and servers.

## 12. Connecting to an MCP Server Using Streamable HTTP

MCP clients can connect to local servers using STDIO or remote servers using Streamable HTTP.

For example, start the calculator server using:

```bash
uv run mcp run server.py --transport streamable-http
```

By default, the development server is available at:

```text
http://localhost:8000/mcp
```

Now create an HTTP client:

```python
import asyncio

from mcp import Client


async def main():

    async with Client("http://localhost:8000/mcp") as client:

        print("Connected to HTTP MCP server!")

        result = await client.call_tool(
            "add_numbers",
            {
                "a": 15,
                "b": 25
            }
        )

        print(result.content)


if __name__ == "__main__":
    asyncio.run(main())
```

Here, passing a URL to `Client` selects the Streamable HTTP transport.

### STDIO vs Streamable HTTP

| STDIO | Streamable HTTP |
|---|---|
| Usually used for local processes. | Used for local or remote HTTP connections. |
| Client launches the server process. | Client connects to an HTTP endpoint. |
| Communicates through standard input and output. | Communicates using HTTP. |
| Useful for local integrations. | Useful for deployed services. |

## 13. Project Structure

A simple MCP Python project can use the following structure:

```text
mcp-python-project/
│
├── .venv/
│
├── server.py
│
├── client.py
│
└── pyproject.toml
```

For larger applications, you can organize your code into separate folders:

```text
mcp-python-project/
│
├── server/
│   ├── __init__.py
│   ├── tools.py
│   ├── resources.py
│   └── prompts.py
│
├── client/
│   ├── __init__.py
│   └── client.py
│
├── tests/
│
└── pyproject.toml
```

This structure makes the application easier to maintain as it grows.

## 14. Testing and Debugging MCP Python Applications

Testing is important to ensure that MCP servers and clients work correctly.

Some common testing approaches include:

### 1. Test the server using MCP Inspector

Run:

```bash
uv run mcp dev server.py
```

Use the Inspector to:

- View available tools.
- Check tool descriptions.
- Provide input arguments.
- Execute tools.
- Inspect results.

### 2. Test Python functions independently

Before testing the complete MCP workflow, test the underlying Python function.

```python
def add_numbers(a: float, b: float) -> float:
    return a + b


print(add_numbers(10, 20))
```

Expected output:

```text
30
```

### 3. Test the client connection

Check whether the client can successfully connect to the server and discover its tools.

### 4. Handle errors

Tool calls can fail because of invalid inputs, unavailable services, permission issues, or server errors.

Applications should handle these failures gracefully.

For example:

```python
try:
    result = await client.call_tool(
        "add_numbers",
        {"a": 10, "b": 20}
    )

    print(result.content)

except Exception as error:
    print(f"Tool execution failed: {error}")
```

This is a basic example. Production applications should handle specific MCP errors and validate inputs appropriately.

## 15. Important MCP Python SDK v2 Notes

The official Python SDK has evolved, so it is important to use examples that match the installed version.

For v2:

| Older v1 API | Current v2 API |
|---|---|
| `FastMCP` | `MCPServer` |
| `ClientSession`-based client setup | High-level `Client` |
| Transport and session setup manually | `Client` manages the connection lifecycle |
| Explicit initialization in typical client examples | Automatic connection negotiation |

For current projects, follow the v2 documentation.

If you are maintaining an older project, check the migration guide before changing its dependencies or imports.

## 16. Real-World Applications of MCP with Python

Python and MCP can be used together in many applications.

| Application | Example |
|---|---|
| AI Research Assistant | Search and retrieve information from external sources. |
| Database Assistant | Execute approved database queries. |
| AI Coding Assistant | Access project files and development tools. |
| Document Assistant | Retrieve documents and provide their content to an LLM. |
| Data Analysis Agent | Retrieve datasets and perform analysis. |
| Automation Assistant | Connect AI applications to external services. |

For example, a Python-based data analysis assistant could connect to a database MCP server, retrieve sales information, and provide the results to an LLM for analysis.

## 17. Best Practices for Python MCP Development

1. Use a virtual environment for each project.
2. Keep your MCP SDK version updated carefully.
3. Use clear tool names and descriptions.
4. Add type hints to tool parameters.
5. Validate user inputs.
6. Use asynchronous programming where appropriate.
7. Handle connection and execution errors.
8. Keep API keys and credentials secure.
9. Apply appropriate access permissions.
10. Test tools before integrating them with an LLM.
11. Separate server, client, and business logic.
12. Require user approval for sensitive operations.

## 18. Key Takeaways

- The MCP Python SDK helps developers build MCP servers and clients.
- `MCPServer` is used to create an MCP server.
- `Client` is used to connect to MCP servers.
- `@mcp.tool()` registers tools.
- `@mcp.resource()` registers resources.
- `@mcp.prompt()` registers reusable prompts.
- Type hints help generate tool input schemas.
- STDIO supports local server processes.
- Streamable HTTP supports HTTP-based connections.
- Async and await are important for MCP client operations.
- MCP can be integrated into larger Python and AI applications.

## 19. Interview Questions and Answers

### Q1. What is the MCP Python SDK?

**Answer:** It is the official Python library for building MCP servers and clients. It provides APIs for registering tools, resources, prompts, and communicating through supported transports.

### Q2. What is `MCPServer`?

**Answer:** `MCPServer` is the high-level server class in the current Python SDK v2. It allows developers to register tools, resources, and prompts using Python functions.

### Q3. What is the purpose of `@mcp.tool()`?

**Answer:** It registers a Python function as an MCP tool so that an MCP client can discover and call it.

### Q4. What is the purpose of `@mcp.resource()`?

**Answer:** It registers a resource that an MCP client can retrieve to access data or context.

### Q5. What is the purpose of `@mcp.prompt()`?

**Answer:** It registers a reusable prompt template that an MCP host can retrieve and use with an LLM.

### Q6. What is the difference between an MCP server and an MCP client?

**Answer:** An MCP server exposes tools, resources, and prompts. An MCP client connects to the server and communicates with those capabilities.

### Q7. Why does MCP use asynchronous programming?

**Answer:** MCP applications often communicate with external processes and services. Asynchronous programming allows applications to handle waiting operations efficiently without blocking the entire program.

### Q8. What is STDIO transport?

**Answer:** STDIO is a transport that allows an MCP client to communicate with a local server process through standard input and output.

### Q9. What is Streamable HTTP?

**Answer:** Streamable HTTP is an MCP transport that allows clients to communicate with servers through HTTP endpoints. It is suitable for local and remote deployments.

### Q10. How can you test an MCP server?

**Answer:** You can use MCP Inspector to discover tools, provide arguments, execute operations, and inspect the results. You can also test Python functions independently and write automated tests.

### Q11. Can Python MCP servers connect to databases?

**Answer:** Yes. Python MCP servers can expose tools that interact with databases. Developers should validate inputs and enforce appropriate database permissions.

### Q12. Does the MCP Python SDK automatically connect an LLM?

**Answer:** No. The SDK provides MCP server and client functionality. The host application must integrate the MCP client with an LLM provider or agent framework.

## 20. Further Reading

- [Official MCP Python SDK Documentation](https://py.sdk.modelcontextprotocol.io/)
- [Official Python SDK GitHub Repository](https://github.com/modelcontextprotocol/python-sdk)
- [Python SDK Client Documentation](https://py.sdk.modelcontextprotocol.io/v2/client/)
- [Python SDK Server Documentation](https://py.sdk.modelcontextprotocol.io/v2/api/mcp/server/mcpserver/server/MCPServer/)
- [MCP Official Documentation](https://modelcontextprotocol.io/)

---

## Next Topic

**21. MCP with LangChain**

File name: `21-mcp-with-langchain.md`

In the next topic, we will explore how to connect MCP servers with LangChain, discover MCP tools, and use them in LLM-powered applications and AI agents.
