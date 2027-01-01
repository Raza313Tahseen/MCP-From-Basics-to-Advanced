# MCP Inspector

## 1. What Is MCP Inspector?

**MCP Inspector** is an interactive developer tool used to test, explore, and debug Model Context Protocol (MCP) servers.

It provides an interface where developers can connect to an MCP server and check whether its tools, resources, and prompts are working correctly.

Instead of writing a separate client application just to test an MCP server, you can use MCP Inspector to interact with the server directly.

### Why Do We Need MCP Inspector?

Imagine you have built an MCP server with three tools:

- `add_numbers`
- `multiply_numbers`
- `get_weather`

Before connecting this server to an AI application, you need to verify:

- Does the server start correctly?
- Can the client discover all three tools?
- Are the tool descriptions correct?
- Does each tool accept the expected input?
- Does each tool return the correct output?
- What happens when invalid input is provided?
- Are errors handled properly?

MCP Inspector helps you perform these checks.

## 2. Main Features

MCP Inspector provides three main ways to interact with MCP servers.

| Mode | Purpose |
|---|---|
| Web UI | Graphical interface for exploring and testing servers |
| CLI | Command-line testing and automation |
| TUI | Interactive terminal interface |

The Web UI is generally the easiest option when learning MCP.

### Important Features

**1. Server Connection**

- Connect to local MCP servers.
- Connect to remote MCP servers.
- Configure supported transports.
- Provide required command-line arguments and environment variables.

**2. Tools Inspection**

- View available tools.
- Read tool descriptions.
- Inspect input schemas.
- Execute tools with custom inputs.
- View tool execution results.

**3. Resources Inspection**

- List available resources.
- Inspect resource metadata.
- Read resource contents.
- Test resource subscriptions where supported.

**4. Prompts Inspection**

- View available prompt templates.
- Check prompt arguments.
- Provide custom prompt inputs.
- Preview generated messages.

**5. Logs and Notifications**

- Inspect server logs.
- View notifications.
- Investigate connection and execution problems.

## 3. How MCP Inspector Works

MCP Inspector acts as an MCP client during testing.

It connects to an MCP server, sends protocol requests, receives responses, and presents the information through its interface.

### Architecture

```text
        Developer
            |
            v
      MCP Inspector
            |
            v
       MCP Client
            |
            | MCP Protocol
            |
            v
        MCP Server
            |
      +-----+------+
      |     |      |
      v     v      v
    Tools Resources Prompts
```

### Working Process

1. The developer starts MCP Inspector.
2. Inspector connects to the selected MCP server.
3. It discovers the server's available capabilities.
4. The developer selects a tool, resource, or prompt.
5. Inspector sends the appropriate MCP request.
6. The server processes the request.
7. Inspector displays the response or error.

**Important:** MCP Inspector is a development and testing tool. It does not automatically become part of your production AI application.

## 4. Prerequisites

Before using MCP Inspector, make sure you have:

- Node.js
- npm or npx
- A working MCP server
- Python and `uv` if your MCP server is built with Python

The current Inspector release requires a supported Node.js version:

- Node.js 22.23.4 or later in the 22.x line.
- Node.js 24.22.1 or later in the 24.x line.
- Node.js 26.12.1 or later in the 26.x line.

Check your installed versions:

```bash
node --version
npm --version
uv --version
```

You do not need to install MCP Inspector globally. It can run directly through `npx`.

## 5. Running MCP Inspector

The general command is:

```bash
npx @modelcontextprotocol/inspector
```

This starts the Web UI without connecting to a particular server.

To connect directly to a local MCP server, provide its startup command.

For example, if your Python MCP server is named `server.py` and uses a `uv` project:

```bash
npx @modelcontextprotocol/inspector uv run python server.py
```

Inspector starts the server and opens its interface in the browser.

The terminal prints a URL containing a per-launch API token. Open the URL printed by the command instead of manually entering a localhost URL.

### What Happens After Launching?

You should be able to:

1. Connect to your MCP server.
2. View the server's available capabilities.
3. Open the Tools, Resources, and Prompts sections.
4. Test supported operations.
5. Inspect responses and errors.

The exact interface can change between Inspector versions.

## 6. Testing an MCP Server Using the Web UI

Let's assume you have already created an MCP server with the following tools:

```python
add_numbers(a, b)
multiply_numbers(a, b)
```

You can test these tools using MCP Inspector.

### Step 1: Start Inspector

Open PowerShell in your MCP server project directory.

Run:

```bash
npx @modelcontextprotocol/inspector uv run python server.py
```

### Step 2: Connect to the Server

Wait for Inspector to launch.

Check that the server connection succeeds.

### Step 3: Open the Tools Section

The Tools section displays the tools exposed by your server.

You should find:

- `add_numbers`
- `multiply_numbers`

### Step 4: Select a Tool

Select `add_numbers`.

Inspector displays the tool description and its input fields.

### Step 5: Provide Input

For example:

```json
{
  "a": 10,
  "b": 20
}
```

### Step 6: Execute the Tool

Run the tool and inspect its response.

Expected result:

```text
30
```

### Step 7: Test Another Tool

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

You have now tested two MCP tools without building a separate client application.

## 7. Testing Tools, Resources, and Prompts

MCP Inspector is useful because it allows you to inspect different MCP capabilities independently.

### Testing Tools

Check:

- Tool names and descriptions.
- Required and optional arguments.
- Input validation.
- Successful execution.
- Error responses.

Example:

```json
{
  "a": 10,
  "b": 20
}
```

### Testing Resources

If your server exposes a resource such as:

```text
company://employees
```

You can:

1. Open the Resources section.
2. Find the resource.
3. Select it.
4. Read its contents.
5. Check its metadata.

### Testing Prompts

Suppose your MCP server exposes a prompt:

```text
summarize_document
```

It accepts a document as an argument.

You can:

1. Open the Prompts section.
2. Select `summarize_document`.
3. Enter the required arguments.
4. Execute the prompt.
5. Inspect the generated messages.

**Remember:** Tools perform operations, resources expose data, and prompts provide reusable message templates.

## 8. Using MCP Inspector CLI

The CLI mode allows developers to test MCP servers directly from the terminal.

It is useful for:

- Automated testing.
- CI/CD pipelines.
- Quick server checks.
- Script-based workflows.

### List Available Tools

```bash
npx @modelcontextprotocol/inspector --cli uv run python server.py --method tools/list
```

This connects to the server and lists its available tools.

### Execute a Tool

```bash
npx @modelcontextprotocol/inspector --cli uv run python server.py --method tools/call --tool-name add_numbers --tool-arg a=10 --tool-arg b=20
```

This calls the `add_numbers` tool with the provided arguments.

### Why Use CLI?

Suppose you are developing several MCP servers.

Instead of opening the Web UI every time, you can use CLI commands to check whether tools are available and whether they execute successfully.

For machine-readable output, the CLI also supports JSON output formatting.

## 9. Using MCP Inspector TUI

TUI stands for **Terminal User Interface**.

It provides an interactive terminal-based way to inspect MCP servers.

Start it using:

```bash
npx @modelcontextprotocol/inspector --tui uv run python server.py
```

TUI is useful when:

- You prefer working in the terminal.
- You do not want to open a browser.
- You are working in a terminal-only environment.

### Web UI vs CLI vs TUI

| Feature | Web UI | CLI | TUI |
|---|---|---|---|
| Graphical interface | Yes | No | Terminal-based |
| Interactive testing | Yes | Command-based | Yes |
| Automation | Limited | Yes | Limited |
| Browser required | Yes | No | No |
| Best for | Learning and exploration | Scripts and CI | Terminal workflows |

## 10. Connecting to a Remote MCP Server

MCP Inspector can also connect to a remote MCP server.

For example:

```bash
npx @modelcontextprotocol/inspector --server-url https://example.com/mcp --transport http
```

Replace the example URL with your actual MCP server endpoint.

For remote servers, you may also need to configure authentication.

Never place real access tokens, API keys, or client secrets in shared commands, screenshots, or GitHub repositories.

## 11. Common Problems and Solutions

| Problem | Possible Solution |
|---|---|
| Node.js version error | Install a supported Node.js release |
| Server fails to start | Check the server command and dependencies |
| Connection fails | Verify the transport and server configuration |
| Tools are missing | Check tool registration in the server |
| Tool execution fails | Verify input arguments and validation |
| Resource cannot be read | Check the resource URI and implementation |
| Prompt does not appear | Verify prompt registration |
| Invalid JSON or protocol output | Check the server's protocol responses |

### Important STDIO Debugging Rule

When using STDIO transport, standard output (`stdout`) is reserved for MCP protocol communication.

Do not print ordinary debugging messages to standard output.

Use Python logging or standard error instead:

```python
import logging
import sys

logging.basicConfig(
    level=logging.INFO,
    stream=sys.stderr
)

logging.info("MCP server started")
```

This prevents debugging messages from interfering with protocol communication.

## 12. Security Considerations

MCP Inspector is a powerful development tool because it can launch local processes and connect to servers.

Follow these precautions:

- Only connect to MCP servers you trust.
- Review the server command before launching it.
- Avoid exposing Inspector's local interface to untrusted networks.
- Do not share the per-launch API token in its URL.
- Protect API keys and OAuth credentials.
- Be careful when testing tools that modify files, databases, or external systems.
- Use test data when possible.
- Review the Inspector's secret-storage behavior, especially on machines without an operating-system keychain.

Inspector helps you test a server, but it does not guarantee that the server is secure.

## 13. MCP Inspector in Real-World Development

Consider a developer building an AI-powered document assistant.

The application contains:

- An MCP server.
- A document-search tool.
- A document-reading resource.
- A summarization prompt.
- An AI application that connects to the server.

Before integrating the MCP server with the AI application, the developer can use Inspector to verify each component.

| Component | What to Verify |
|---|---|
| Document-search tool | Search results are correct |
| Document resource | Document contents are accessible |
| Summarization prompt | Required arguments work |
| Server connection | Connection is stable |
| Error handling | Invalid requests return useful errors |

Once the individual components work correctly, the developer can integrate the server into the AI application.

## 14. Best Practices

1. Test your MCP server before integrating it with an LLM.
2. Verify every registered tool.
3. Test both valid and invalid inputs.
4. Check resource contents and metadata.
5. Test prompt arguments and generated messages.
6. Review logs when something fails.
7. Use CLI mode for repeatable automated checks.
8. Never expose credentials in shared logs.
9. Test destructive operations carefully.
10. Combine Inspector testing with automated unit and integration tests.

## 15. Interview Questions and Answers

### Q1. What is MCP Inspector?

MCP Inspector is an interactive developer tool used to test, explore, and debug MCP servers.

### Q2. Why do we use MCP Inspector?

We use it to verify server connections, discover tools, inspect resources and prompts, execute tools, and troubleshoot errors without building a separate client.

### Q3. Is MCP Inspector an MCP client?

Yes. It acts as an MCP client when communicating with MCP servers.

### Q4. Do we need to install MCP Inspector?

Not necessarily. We can run it directly using `npx @modelcontextprotocol/inspector`.

### Q5. What are the main modes of MCP Inspector?

The three main modes are:

- Web UI
- CLI
- TUI

### Q6. Can MCP Inspector test tools?

Yes. It can list tools, display their descriptions and input schemas, execute them, and show their results.

### Q7. Can MCP Inspector test resources and prompts?

Yes. It can inspect resource metadata and contents, and test prompt templates with custom arguments.

### Q8. Can MCP Inspector connect to remote MCP servers?

Yes. It supports remote connections using supported transports, including Streamable HTTP.

### Q9. What is the difference between MCP Inspector and an MCP server?

An MCP server provides capabilities such as tools, resources, and prompts. MCP Inspector connects to that server to test and inspect those capabilities.

### Q10. Is MCP Inspector required in production?

No. It is primarily a developer tool for testing and debugging MCP servers.

### Q11. What is the difference between CLI and TUI?

CLI is designed for command-based execution and automation. TUI provides an interactive terminal interface.

### Q12. Does MCP Inspector guarantee that an MCP server is secure?

No. It helps developers inspect and test servers, but security still depends on proper authentication, authorization, input validation, and safe implementation.

## 16. Summary

In this topic, we learned:

- What MCP Inspector is.
- Why developers use it.
- How MCP Inspector communicates with MCP servers.
- Its Web UI, CLI, and TUI modes.
- How to start and connect an MCP server.
- How to test tools, resources, and prompts.
- How to inspect remote MCP servers.
- Common debugging problems.
- Security considerations and best practices.

**Key takeaway:** MCP Inspector makes MCP server development easier by allowing developers to connect, explore, test, and debug server capabilities before integrating them into AI applications.

## 17. Further Reading

- [Official MCP Inspector Documentation](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector)
- [MCP Inspector GitHub Repository](https://github.com/modelcontextprotocol/inspector)
- [MCP Inspector CLI Documentation](https://github.com/modelcontextprotocol/inspector/tree/main/clients/cli)

---

## Next Topic

`28-mcp-with-databases.md`
