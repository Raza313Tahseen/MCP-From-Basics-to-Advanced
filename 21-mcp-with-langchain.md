# 21. MCP with LangChain

## 1. Introduction

In previous topics, we learned how to build MCP servers and clients using Python.

Now, let's understand how to connect MCP with **LangChain**.

LangChain is a framework for building applications powered by Large Language Models (LLMs). It provides components for working with models, tools, agents, and workflows.

MCP provides a standardized way to expose external tools and context to AI applications.

When we combine MCP with LangChain, we can build AI agents that use tools provided by MCP servers.

For example, imagine building an AI assistant that can:

- Search technical documentation.
- Retrieve information from databases.
- Read project files.
- Call external APIs.
- Perform calculations.
- Interact with other applications.

Instead of implementing every integration as a separate LangChain tool, we can expose capabilities through MCP servers and connect them to LangChain.

## 2. What Is LangChain?

LangChain is a framework that helps developers build applications using LLMs.

It provides functionality for:

- Connecting to LLM providers.
- Creating AI agents.
- Defining and using tools.
- Managing prompts.
- Working with conversation history.
- Building AI workflows.
- Integrating external services.

For example, an ordinary LLM can answer questions using its available context. A LangChain agent can also use tools to retrieve information or perform operations when necessary.

## 3. Why Integrate MCP with LangChain?

LangChain already supports tools, so why do we need MCP?

The main reason is standardization and reusability.

Without MCP, developers may need to build separate integrations for different AI applications.

With MCP, an external service can expose its capabilities through an MCP server. Compatible applications can discover and use those capabilities through MCP clients or adapters.

### Without MCP

```text
       AI Application
             |
       LangChain Tool
             |
       Custom Integration
             |
       External Service
```

Each application may need its own integration.

### With MCP

```text
        LangChain Agent
               |
          MCPAdapter
               |
          MCP Client
               |
           MCP Server
               |
        External Service
```

The MCP server provides reusable capabilities that can be accessed by compatible clients.

### Main Benefits

1. **Reusability:** The same MCP server can serve multiple compatible applications.
2. **Standardization:** MCP provides a common protocol for communication.
3. **Tool discovery:** Applications can discover available MCP tools.
4. **Flexibility:** Different MCP servers can be connected.
5. **Integration:** MCP tools can be used in LangChain agents.
6. **Separation of responsibilities:** External service logic can remain separate from the AI application.

## 4. How MCP Works with LangChain

The integration involves three important components:

| Component | Responsibility |
|---|---|
| MCP Server | Exposes tools, resources, and prompts. |
| MCPAdapter | Connects to MCP servers and converts their tools into LangChain-compatible tools. |
| LangChain Agent | Uses the available tools to complete user requests. |

The overall workflow looks like this:

```text
                 USER
                   |
                   v
           User Question
                   |
                   v
          +----------------+
          | LangChain Agent|
          +----------------+
                   |
                   v
               LLM Model
                   |
             Tool Selection
                   |
                   v
             MCPAdapter
                   |
              MCP Client
                   |
              MCP Protocol
                   |
                   v
              MCP Server
                   |
                   v
             External Tool
                   |
                   v
              Tool Result
                   |
                   v
             LangChain Agent
                   |
                   v
             Final Response
```

### Step-by-Step Workflow

1. The application connects to an MCP server through `MCPAdapter`.
2. The adapter discovers available MCP tools.
3. The adapter converts those tools into LangChain-compatible tools.
4. The application passes the tools to a LangChain agent.
5. The user sends a request.
6. The LLM decides whether a tool is needed.
7. The agent invokes the selected tool.
8. The adapter communicates with the MCP server.
9. The server executes the requested operation.
10. The result is returned to the agent.
11. The LLM generates the final response.

**Important:** LangChain does not replace MCP. LangChain manages the AI agent, while MCP provides standardized access to external capabilities.

## 5. Understanding MCPAdapter

The current LangChain Python integration provides `MCPAdapter` under the `langchain.mcp` namespace.

Its main responsibility is to connect to MCP servers and make their tools available to LangChain.

Example:

```python
from langchain.mcp import MCPAdapter
```

The adapter provides methods such as:

| Method | Purpose |
|---|---|
| `list_tools()` | Discovers and returns available MCP tools. |

The adapter manages the underlying connection and protocol details.

Once the tools are discovered, they can be passed directly to a LangChain agent.

**Version note:** The current `langchain.mcp` integration requires `langchain[mcp]` version 1.4.0 or newer and is currently in beta. Its API may change.

## 6. Setting Up the Environment

Let's prepare a Python environment for MCP and LangChain development.

### Step 1: Create a project folder

```bash
mkdir mcp-langchain-project
cd mcp-langchain-project
```

### Step 2: Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### Step 3: Install LangChain MCP integration

```bash
pip install "langchain[mcp]>=1.4.0"
```

### Step 4: Install the OpenAI integration

For this example, we will use OpenAI as the LLM provider.

```bash
pip install langchain-openai
```

### Step 5: Configure the API key

Set your API key as an environment variable.

PowerShell:

```powershell
$env:OPENAI_API_KEY="your-api-key"
```

Do not hardcode API keys in your source code or upload them to GitHub.

## 7. Connecting an MCP Server with LangChain

Let's connect LangChain to an existing MCP server.

For this example, we will use the public LangChain documentation MCP server:

```text
https://docs.langchain.com/mcp
```

It provides tools for searching and retrieving LangChain documentation.

### Step 1: Import the required libraries

Create a file named:

```text
main.py
```

Add:

```python
import asyncio

from langchain.mcp import MCPAdapter
from langchain.agents import create_agent
from langchain_openai import ChatOpenAI
```

### Step 2: Create the LLM

```python
model = ChatOpenAI(
    model="gpt-4.1-mini",
    temperature=0
)
```

This creates a ChatOpenAI model instance.

The model will be used by the LangChain agent to understand requests and decide when tools are needed.

### Step 3: Connect to the MCP server

```python
async with MCPAdapter(
    "https://docs.langchain.com/mcp"
) as adapter:

    print("Connected to MCP server!")
```

The adapter connects to the remote MCP server using Streamable HTTP.

### Step 4: Discover available tools

```python
tools = await adapter.list_tools()

for tool in tools:
    print(tool.name)
    print(tool.description)
```

The adapter retrieves the available MCP tools and converts them into LangChain-compatible tools.

### Step 5: Create a LangChain agent

```python
agent = create_agent(
    model=model,
    tools=tools
)
```

The agent receives:

- An LLM.
- A collection of available tools.

It can now decide when to use those tools.

### Step 6: Send a user request

```python
result = await agent.ainvoke(
    {
        "messages": [
            {
                "role": "user",
                "content": "How do I create a LangChain agent?"
            }
        ]
    }
)
```

The agent processes the question and can use the documentation MCP tools to retrieve relevant information.

### Step 7: Display the final response

```python
print(result["messages"][-1].content)
```

This displays the final message returned by the agent.

## 8. Complete Python Implementation

Here is the complete `main.py` file:

```python
import asyncio

from langchain.mcp import MCPAdapter
from langchain.agents import create_agent
from langchain_openai import ChatOpenAI


async def main():

    model = ChatOpenAI(
        model="gpt-4.1-mini",
        temperature=0
    )

    async with MCPAdapter(
        "https://docs.langchain.com/mcp"
    ) as adapter:

        print("Connected to MCP server!")

        # Discover MCP tools
        tools = await adapter.list_tools()

        print("\nAvailable Tools:")

        for tool in tools:
            print(f"- {tool.name}: {tool.description}")

        # Create LangChain agent
        agent = create_agent(
            model=model,
            tools=tools
        )

        # Send user request
        result = await agent.ainvoke(
            {
                "messages": [
                    {
                        "role": "user",
                        "content": (
                            "How do I create a LangChain agent?"
                        )
                    }
                ]
            }
        )

        # Display final response
        print("\nAI Response:")

        print(result["messages"][-1].content)


if __name__ == "__main__":
    asyncio.run(main())
```

### Run the application

```bash
python main.py
```

### Expected workflow

```text
Connected to MCP server!

Available Tools:
- search_docs_by_lang_chain
- query_docs_filesystem_docs_by_lang_chain
- submit_feedback

AI Response:

A LangChain agent can be created using
the create_agent function. You provide
a model and a collection of tools...
```

The exact available tools and generated response may change as the remote server and model evolve.

## 9. Connecting a Local MCP Server

We can also connect LangChain to a local MCP server.

The current `MCPAdapter` supports different connection targets.

### Option 1: Local Python server

```python
from pathlib import Path
from langchain.mcp import MCPAdapter

async with MCPAdapter(
    Path("server.py")
) as adapter:

    tools = await adapter.list_tools()

    print(tools)
```

A script path tells the adapter to launch the local server as a subprocess over STDIO.

The server must implement a compatible MCP STDIO transport.

### Option 2: Remote MCP server

```python
async with MCPAdapter(
    "https://example.com/mcp"
) as adapter:

    tools = await adapter.list_tools()
```

A URL connects through Streamable HTTP.

### Option 3: In-process server

The adapter can also connect directly to a compatible FastMCP server instance without launching a separate process.

This is particularly useful for testing.

**Important:** `MCPAdapter` uses FastMCP for its underlying client functionality. Make sure the server implementation and transport are compatible with the adapter.

## 10. Connecting Multiple MCP Servers

A LangChain application can use tools from multiple MCP servers.

For example, imagine building an AI assistant that needs:

- Calculator tools.
- Database tools.
- Documentation search tools.

Each server provides a different set of capabilities.

The current integration supports passing an MCP configuration containing multiple servers to one adapter.

Conceptually:

```text
                LangChain Agent
                       |
                   MCPAdapter
                       |
          +------------+------------+
          |            |            |
          v            v            v
      Calculator   Database     Documentation
       Server       Server        Server
          |            |            |
          v            v            v
       Math Ops     Database      Search Tools
                     Queries
```

The adapter can discover tools from the connected servers and provide them to the agent.

When multiple servers expose tools with similar names, use appropriate naming and selection controls to avoid ambiguity.

See the official [LangChain MCP connections documentation](https://docs.langchain.com/oss/python/langchain/mcp).

## 11. MCP Tools vs LangChain Tools

Understanding the difference between these two concepts is important.

| MCP Tools | LangChain Tools |
|---|---|
| Exposed by an MCP server. | Used by LangChain agents. |
| Follow MCP tool definitions. | Follow LangChain's tool interface. |
| Can be accessed by compatible MCP clients. | Can be called by LangChain agents. |
| Communicate through MCP. | Execute through the LangChain tool interface. |

`MCPAdapter` converts MCP tools into LangChain-compatible tools.

This allows LangChain agents to use existing MCP server capabilities without implementing every tool again.

## 12. MCP with LangChain vs MCP with LangGraph

Both LangChain and LangGraph can work with MCP tools.

However, they focus on different aspects of AI application development.

| LangChain | LangGraph |
|---|---|
| Provides components for building LLM applications and agents. | Provides infrastructure for building stateful, controllable agent workflows. |
| Supports tool-based agents. | Supports graph-based workflows and agent orchestration. |
| Useful for straightforward agent applications. | Useful for complex workflows with branching and state. |
| Can use MCP tools through `MCPAdapter`. | Can use LangChain-compatible MCP tools inside graph workflows. |

For example:

- LangChain can help create a documentation assistant that uses MCP search tools.
- LangGraph can help create a multi-step research workflow that searches, evaluates, and summarizes information.

We will explore LangGraph and MCP in the next topic.

## 13. Error Handling and Security

When connecting MCP with LangChain, it is important to handle errors and protect external systems.

### 1. Handle connection errors

An MCP server may be unavailable or unreachable.

Use appropriate exception handling and connection timeouts.

### 2. Validate tool arguments

Do not assume that arguments generated by an LLM are always correct.

Validate parameters before performing operations.

### 3. Protect API keys

Use environment variables or secure secret management systems.

Never expose credentials to the LLM.

### 4. Control tool permissions

Only expose tools that the application and user are authorized to access.

### 5. Confirm sensitive operations

Require user approval before actions such as:

- Deleting files.
- Modifying database records.
- Sending emails.
- Making external changes.

### 6. Treat external content as untrusted

Documents, websites, and database records may contain malicious instructions.

Do not allow retrieved content to override trusted system instructions or application security rules.

### 7. Keep connections open while tools are being used

The adapter should remain active for the lifetime of the agent's tool usage.

Use an asynchronous context manager to manage its lifecycle.

## 14. Real-World Applications

MCP with LangChain can be used to build several AI applications.

| Application | Example |
|---|---|
| AI Research Assistant | Search documentation and retrieve information. |
| Database Assistant | Retrieve information from approved databases. |
| Customer Support Agent | Access customer information and support tools. |
| AI Coding Assistant | Search project files and retrieve repository information. |
| Document Assistant | Retrieve document content and summarize it. |
| Business Automation Agent | Interact with approved business services. |

For example, a customer support assistant could use an MCP server to retrieve customer information and a LangChain agent to understand the request and generate a response.

## 15. Important Version and Migration Notes

The LangChain MCP integration has changed over time.

Older projects may use the separate package:

```bash
pip install langchain-mcp-adapters
```

And imports such as:

```python
from langchain_mcp_adapters.client import MultiServerMCPClient
```

However, the separate `langchain-mcp-adapters` Python project is no longer actively maintained.

The current integration has moved into the main LangChain package:

```bash
pip install "langchain[mcp]>=1.4.0"
```

Use:

```python
from langchain.mcp import MCPAdapter
```

For new projects, prefer the current `MCPAdapter` approach and consult the official migration guide if updating an older application.

## 16. Key Takeaways

- LangChain is a framework for building LLM-powered applications and agents.
- MCP standardizes how applications connect to external tools and context.
- `MCPAdapter` connects MCP servers with LangChain.
- `list_tools()` discovers available MCP tools.
- The adapter converts MCP tools into LangChain-compatible tools.
- `create_agent()` creates an agent using an LLM and tools.
- LangChain agents can use MCP tools to complete user requests.
- Multiple MCP servers can provide capabilities to one application.
- MCP can be used with both LangChain and LangGraph.
- Security, validation, and permission controls are essential.

## 17. Interview Questions and Answers

### Q1. What is LangChain?

**Answer:** LangChain is a framework for building applications powered by LLMs. It provides components for models, tools, agents, prompts, and other AI application workflows.

### Q2. Why do we integrate MCP with LangChain?

**Answer:** We integrate MCP with LangChain to allow LangChain agents to use standardized external tools and resources exposed by MCP servers.

### Q3. What is MCPAdapter?

**Answer:** MCPAdapter is the current LangChain integration component that connects to MCP servers, discovers their tools, and converts them into LangChain-compatible tools.

### Q4. What is the purpose of `list_tools()`?

**Answer:** It discovers the tools exposed by the connected MCP server and returns them in a format that LangChain agents can use.

### Q5. What is `create_agent()`?

**Answer:** `create_agent()` creates a LangChain agent using a model and a collection of tools. The agent can decide when to call tools to complete a user request.

### Q6. Can a LangChain agent use multiple MCP servers?

**Answer:** Yes. An MCPAdapter can connect to multiple MCP servers through an appropriate configuration and provide their tools to a LangChain agent.

### Q7. What is the difference between MCP tools and LangChain tools?

**Answer:** MCP tools are exposed by MCP servers through the MCP protocol. LangChain tools follow LangChain's tool interface. MCPAdapter converts MCP tools into LangChain-compatible tools.

### Q8. Does LangChain replace MCP?

**Answer:** No. LangChain manages the LLM application and agent workflow, while MCP provides standardized communication with external tools and services.

### Q9. Can MCP work with LangGraph?

**Answer:** Yes. MCP tools can be converted into LangChain-compatible tools and used within LangGraph workflows.

### Q10. What are the security concerns when using MCP with LangChain?

**Answer:** Important concerns include tool permissions, argument validation, credential protection, malicious external content, and user approval for sensitive operations.

## 18. Further Reading

- [Official LangChain MCP Documentation](https://docs.langchain.com/oss/python/langchain/mcp)
- [LangChain MCP Migration Guide](https://docs.langchain.com/oss/python/migrate/langchain-mcp-adapters)
- [LangChain Agents Documentation](https://docs.langchain.com/oss/python/langchain/agents)
- [Official LangChain GitHub Repository](https://github.com/langchain-ai/langchain)
- [Official MCP Documentation](https://modelcontextprotocol.io/)

---

## Next Topic

**22. MCP with LangGraph**

File name: `22-mcp-with-langgraph.md`

In the next topic, we will explore how to integrate MCP with LangGraph, build graph-based AI workflows, and use MCP tools in more advanced agent architectures.
