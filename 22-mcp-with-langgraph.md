# 22. MCP with LangGraph

## 1. Introduction

In previous topics, we learned how to connect MCP with Python and LangChain.

Now, let's explore how to integrate **Model Context Protocol (MCP) with LangGraph**.

LangGraph is a framework for building stateful, controllable AI agent workflows using graphs.

It helps developers build AI applications that can:

- Execute multiple steps.
- Make decisions based on results.
- Use external tools.
- Maintain conversation state.
- Handle errors and retries.
- Pause for human approval.
- Manage complex agent workflows.

When we combine MCP with LangGraph, we can build AI agents that use external tools through MCP servers while managing their execution through a graph.

For example, imagine building an AI research assistant that can:

1. Search for information.
2. Retrieve relevant documents.
3. Analyze the retrieved information.
4. Check whether more research is required.
5. Generate a final report.

MCP provides access to external capabilities, while LangGraph controls the workflow.

## 2. What Is LangGraph?

LangGraph is a framework for building stateful and multi-step AI applications.

It represents an application as a graph containing nodes and edges.

### Important Components

| Component | Purpose |
|---|---|
| State | Stores information shared between graph steps. |
| Node | Performs an operation or executes logic. |
| Edge | Defines the connection between nodes. |
| Conditional Edge | Determines the next step based on a condition. |
| StateGraph | Defines the graph structure. |
| Checkpointer | Saves graph state so execution can be resumed. |

For example, an AI agent might follow this workflow:

```text
          User Request
                |
                v
          Analyze Request
                |
                v
         Select Next Step
                |
          +-----+-----+
          |           |
          v           v
       Use Tool    No Tool
          |           |
          v           |
      Tool Result     |
          |           |
          +-----+-----+
                |
                v
          Final Response
```

LangGraph allows developers to define this workflow explicitly.

## 3. Why Integrate MCP with LangGraph?

LangGraph can already use Python tools. So why do we need MCP?

The main reason is to separate external tool connectivity from agent workflow management.

Without MCP, developers may need to implement individual integrations directly inside their applications.

With MCP, external services can expose their capabilities through MCP servers.

LangGraph can then use those capabilities through MCP-compatible tools.

### Without MCP

```text
       LangGraph Agent
              |
       Custom Python Tools
              |
       Custom Integrations
              |
       External Services
```

### With MCP

```text
        LangGraph Agent
               |
          MCP Tools
               |
          MCP Client
               |
          MCP Server
               |
        External Services
```

### Main Benefits

1. **Reusability:** The same MCP server can be used by different compatible applications.
2. **Standardization:** MCP provides a common protocol for connecting external capabilities.
3. **Workflow control:** LangGraph manages the sequence of operations.
4. **Flexibility:** Multiple MCP servers can provide tools to one agent.
5. **State management:** LangGraph can maintain information throughout a workflow.
6. **Human approval:** Sensitive operations can include approval steps.
7. **Error handling:** Workflows can include retry and recovery logic.

## 4. How MCP Works with LangGraph

There are four important components:

| Component | Responsibility |
|---|---|
| LLM | Understands requests and decides which tools are needed. |
| LangGraph | Controls the agent workflow and state transitions. |
| MCP Client or Adapter | Communicates with MCP servers. |
| MCP Server | Exposes tools and executes operations. |

### Architecture

```text
                    USER
                      |
                      v
                User Request
                      |
                      v
             +------------------+
             |    LangGraph     |
             |                  |
             |  +------------+  |
             |  |  LLM Node  |  |
             |  +------------+  |
             |        |         |
             |   Tool Decision  |
             |        |         |
             |  +------------+  |
             |  |  ToolNode  |  |
             |  +------------+  |
             +--------|---------+
                      |
                MCP Adapter
                      |
                  MCP Client
                      |
                 MCP Protocol
                      |
                      v
                 MCP Server
                      |
                      v
                External Tools
                      |
                      v
                 Tool Result
                      |
                      v
                LangGraph
                      |
                      v
               Final Response
```

### Step-by-Step Workflow

1. The user sends a request.
2. LangGraph receives the request and stores it in the graph state.
3. The LLM analyzes the request.
4. The LLM decides whether an external tool is required.
5. If a tool is required, LangGraph routes execution to a tool node.
6. The tool node executes the selected MCP-backed tool.
7. The MCP client communicates with the MCP server.
8. The MCP server performs the requested operation.
9. The tool result is added to the graph state.
10. LangGraph sends the updated conversation back to the LLM.
11. The LLM generates a final response or requests another tool.
12. The graph finishes when the LLM provides a final answer.

**Important:** MCP handles communication with external servers. LangGraph manages the application workflow.

## 5. Understanding ToolNode and Conditional Edges

Two important LangGraph components are commonly used when building tool-calling agents.

### ToolNode

`ToolNode` executes tools requested by an LLM.

Example:

```python
from langgraph.prebuilt import ToolNode

tool_node = ToolNode(tools)
```

Here, `tools` contains the LangChain-compatible tools discovered from MCP servers.

### tools_condition

`tools_condition` checks whether the latest AI message contains a tool call.

Example:

```python
from langgraph.prebuilt import tools_condition
```

It helps determine whether the graph should:

- Execute the requested tools.
- Finish the workflow and return the final response.

### How They Work Together

```text
             LLM Node
                |
                v
          tools_condition
                |
         +------+------+
         |             |
         v             v
      Tool Call     No Tool Call
         |             |
         v             v
      ToolNode         END
         |
         v
      LLM Node
```

This creates a loop where the LLM can call tools, receive their results, and continue reasoning.

## 6. Setting Up the Environment

Let's prepare a Python environment for MCP and LangGraph development.

### Step 1: Create a project folder

```bash
mkdir mcp-langgraph-project
cd mcp-langgraph-project
```

### Step 2: Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### Step 3: Install required packages

```bash
pip install -U langgraph "langchain[mcp]>=1.4.0" langchain-openai
```

These packages provide:

- `langgraph`: Graph-based workflow development.
- `langchain[mcp]`: MCP integration for LangChain.
- `langchain-openai`: OpenAI model integration.

### Step 4: Configure the API key

PowerShell:

```powershell
$env:OPENAI_API_KEY="your-api-key"
```

Never hardcode API keys in your source code or upload them to GitHub.

## 7. Connecting an MCP Server to LangGraph

Let's use the calculator MCP server from our earlier topics.

It provides two tools:

- `add_numbers`
- `multiply_numbers`

We will connect the server to LangGraph and create an agent that can perform calculations.

For this example, we will use a remote MCP endpoint as a connection example:

```text
https://example.com/mcp
```

Replace this placeholder with the actual Streamable HTTP endpoint of your MCP server.

### Step 1: Import the required libraries

Create a file named:

```text
main.py
```

Add:

```python
import asyncio

from langchain.mcp import MCPAdapter
from langchain_openai import ChatOpenAI

from langgraph.graph import (
    START,
    END,
    MessagesState,
    StateGraph
)

from langgraph.prebuilt import (
    ToolNode,
    tools_condition
)
```

### Step 2: Create the LLM

```python
model = ChatOpenAI(
    model="gpt-4.1-mini",
    temperature=0
)
```

The LLM analyzes user requests and decides whether to call a tool.

### Step 3: Connect to the MCP server

```python
async with MCPAdapter(
    "https://example.com/mcp"
) as adapter:

    tools = await adapter.list_tools()
```

The adapter connects to the MCP server and discovers its available tools.

### Step 4: Bind the tools to the LLM

```python
model_with_tools = model.bind_tools(tools)
```

This makes the discovered tools available to the model through LangChain's tool-calling interface.

### Step 5: Create the LLM node

```python
async def call_model(state: MessagesState):

    response = await model_with_tools.ainvoke(
        state["messages"]
    )

    return {
        "messages": [response]
    }
```

The node sends the conversation to the LLM and adds the response to the graph state.

### Step 6: Create the tool node

```python
tool_node = ToolNode(tools)
```

This node executes tools requested by the LLM.

### Step 7: Create the graph

```python
builder = StateGraph(MessagesState)

builder.add_node("call_model", call_model)
builder.add_node("tools", tool_node)

builder.add_edge(START, "call_model")

builder.add_conditional_edges(
    "call_model",
    tools_condition
)

builder.add_edge("tools", "call_model")

graph = builder.compile()
```

Let's understand the important operations:

- `StateGraph(MessagesState)` creates a graph with message-based state.
- `add_node()` adds operations to the graph.
- `add_edge()` defines the execution order.
- `add_conditional_edges()` selects the next node based on the latest model response.
- `compile()` creates an executable graph.

### Step 8: Execute the graph

```python
result = await graph.ainvoke(
    {
        "messages": [
            {
                "role": "user",
                "content": "What is 25 multiplied by 4?"
            }
        ]
    }
)

print(result["messages"][-1].content)
```

The LLM can select `multiply_numbers`, execute it through the MCP adapter, and use the result to answer the user.

## 8. Complete Python Implementation

Here is the complete example.

Replace the placeholder MCP URL with your actual running server endpoint.

Create `main.py`:

```python
import asyncio

from langchain.mcp import MCPAdapter
from langchain_openai import ChatOpenAI

from langgraph.graph import (
    START,
    END,
    MessagesState,
    StateGraph
)

from langgraph.prebuilt import (
    ToolNode,
    tools_condition
)


async def main():

    # Initialize the LLM
    model = ChatOpenAI(
        model="gpt-4.1-mini",
        temperature=0
    )

    # Connect to the MCP server
    async with MCPAdapter(
        "https://example.com/mcp"
    ) as adapter:

        print("Connected to MCP server!")

        # Discover MCP tools
        tools = await adapter.list_tools()

        print("\nAvailable MCP Tools:")

        for tool in tools:
            print(f"- {tool.name}: {tool.description}")

        # Make MCP tools available to the LLM
        model_with_tools = model.bind_tools(tools)

        # Define the LLM node
        async def call_model(state: MessagesState):

            response = await model_with_tools.ainvoke(
                state["messages"]
            )

            return {
                "messages": [response]
            }

        # Define the tool execution node
        tool_node = ToolNode(tools)

        # Build the graph
        builder = StateGraph(MessagesState)

        builder.add_node("call_model", call_model)
        builder.add_node("tools", tool_node)

        builder.add_edge(START, "call_model")

        builder.add_conditional_edges(
            "call_model",
            tools_condition
        )

        builder.add_edge("tools", "call_model")

        # Compile the graph
        graph = builder.compile()

        # Execute the graph
        result = await graph.ainvoke(
            {
                "messages": [
                    {
                        "role": "user",
                        "content": (
                            "What is 25 multiplied by 4?"
                        )
                    }
                ]
            }
        )

        print("\nFinal Response:")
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

Available MCP Tools:
- add_numbers
- multiply_numbers

User:
What is 25 multiplied by 4?

LLM:
Selects multiply_numbers.

MCP Server:
Executes multiplication.

Tool Result:
100

Final Response:
25 multiplied by 4 is 100.
```

The exact output depends on the server, model, and tool definitions.

**Note:** This example uses a remote HTTP connection. For a local STDIO server, configure the adapter using the appropriate local server connection supported by your installed integration.

## 9. Understanding State Management in LangGraph

State is one of the most important concepts in LangGraph.

State stores information that can be accessed and updated by graph nodes.

For an AI agent, state may contain:

- User messages.
- LLM responses.
- Tool calls.
- Tool results.
- Intermediate information.
- Workflow status.

In our previous example, we used:

```python
MessagesState
```

It provides a message-based state structure.

Example:

```python
{
    "messages": [
        {
            "role": "user",
            "content": "Calculate 10 + 20"
        }
    ]
}
```

After the LLM requests a tool, the graph stores the AI message containing the tool call.

After the tool executes, its result is added to the message history.

The LLM can then use the updated state to generate its final response.

### Why Is State Important?

Imagine an agent that performs multiple operations:

1. Search for customer information.
2. Retrieve the customer's order.
3. Check the order status.
4. Generate a response.

The agent needs to preserve information from previous steps.

LangGraph state makes this possible.

## 10. Connecting Multiple MCP Servers

A LangGraph application can use tools from multiple MCP servers.

For example:

| MCP Server | Available Capabilities |
|---|---|
| Calculator Server | Addition and multiplication. |
| Database Server | Retrieve database records. |
| Filesystem Server | Read permitted files. |
| Documentation Server | Search technical documentation. |

The application can discover tools from multiple servers and make them available to the same graph.

### Architecture

```text
                 LangGraph
                     |
                  LLM Node
                     |
                  ToolNode
                     |
                 MCP Clients
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
   Calculator     Database     Filesystem
    Server         Server        Server
       |             |             |
       v             v             v
   Calculations   Records      Documents
```

This allows one agent to use capabilities from different systems.

The host application must still manage server connections, tool naming, permissions, and error handling.

## 11. Conditional Workflows with MCP

One major advantage of LangGraph is that we can create workflows with conditional execution.

For example, consider a research assistant.

It should:

1. Receive a research question.
2. Search external information.
3. Evaluate the search results.
4. Decide whether more information is required.
5. Generate a final answer.

The workflow can look like this:

```text
             User Question
                    |
                    v
              Search Node
                    |
                    v
            Evaluate Results
                    |
              +-----+-----+
              |           |
              v           v
          More Search   Sufficient
              |           |
              v           v
          Search Again  Final Answer
              |           |
              +-----------+
```

LangGraph makes it possible to define these conditional paths.

MCP provides the external search tools used by the workflow.

## 12. Human-in-the-Loop with MCP

Some MCP tools can perform sensitive operations.

For example:

- Delete a file.
- Update a database record.
- Send an email.
- Modify an application setting.

It may not be appropriate to let an LLM execute these actions without approval.

LangGraph supports human-in-the-loop workflows.

A typical approval process looks like this:

```text
            User Request
                  |
                  v
              LLM Node
                  |
                  v
          Select MCP Tool
                  |
                  v
          Approval Required
                  |
            +-----+-----+
            |           |
            v           v
         Approved     Rejected
            |           |
            v           v
        Execute Tool  Stop Action
            |
            v
        Return Result
            |
            v
        Final Response
```

LangGraph can use interrupts and checkpointing to pause execution and resume it after a human decision.

**Important:** An approval workflow must be implemented explicitly. Connecting MCP to LangGraph does not automatically require confirmation for sensitive operations.

## 13. Error Handling and Security

When integrating MCP with LangGraph, security and reliability are important.

### 1. Validate tool arguments

Check all tool inputs before execution.

### 2. Apply access permissions

Expose only the tools that the application and user are authorized to access.

### 3. Handle server connection failures

An MCP server may become unavailable. Handle connection failures and provide appropriate error messages.

### 4. Implement retries carefully

Some operations can be retried safely, but actions such as sending payments or creating records may produce duplicate effects.

Use retries only when their behavior is understood.

### 5. Protect API credentials

Store API keys and tokens in environment variables or secure secret-management systems.

### 6. Require approval for sensitive actions

Use human-in-the-loop workflows for operations that need user confirmation.

### 7. Treat external content as untrusted

Files, websites, and database records may contain malicious instructions. Treat retrieved content as data rather than trusted instructions.

### 8. Use checkpointing where necessary

Checkpoints can help preserve graph state and support recovery or resuming interrupted workflows.

## 14. Real-World Applications

MCP with LangGraph can be used to build advanced AI applications.

| Application | Example |
|---|---|
| AI Research Agent | Search multiple sources and generate research reports. |
| Customer Support Agent | Retrieve customer records and order information. |
| Data Analysis Agent | Query databases and analyze results. |
| AI Coding Assistant | Read project files and interact with development tools. |
| Document Processing Agent | Retrieve documents, extract information, and summarize content. |
| Business Automation Agent | Execute approved operations across business systems. |

### Example: Customer Support Agent

Imagine a customer asks:

> Where is my latest order?

The LangGraph workflow could:

1. Understand the request.
2. Retrieve the customer information.
3. Call an order-status MCP tool.
4. Receive the latest order details.
5. Generate a response.

MCP handles access to the order system, while LangGraph manages the sequence of steps.

## 15. LangChain vs LangGraph with MCP

Both frameworks can work with MCP tools, but their main focus is different.

| LangChain | LangGraph |
|---|---|
| Provides components for building LLM applications and agents. | Provides infrastructure for building stateful workflows. |
| Supports tool-based agents. | Supports graph-based execution and conditional routing. |
| Useful for straightforward agent applications. | Useful for complex, multi-step workflows. |
| Can use MCP tools through adapters. | Can use MCP tools inside graph nodes and tool-execution workflows. |
| Provides agent-building abstractions. | Provides explicit control over execution flow and state. |

### When Should You Use Each?

Use LangChain when you need a relatively straightforward LLM application or tool-using agent.

Use LangGraph when you need more control over state, branching, retries, approvals, and multi-step execution.

They can also be used together.

## 16. Key Takeaways

- LangGraph is a framework for building stateful AI workflows.
- MCP provides standardized communication with external tools and services.
- LangGraph can use MCP tools through compatible adapters.
- `StateGraph` defines the graph structure.
- Nodes perform operations.
- Edges define execution flow.
- Conditional edges determine the next step.
- `ToolNode` executes tool calls.
- `tools_condition` routes execution based on the LLM response.
- State preserves information throughout the workflow.
- Human-in-the-loop patterns can protect sensitive operations.
- Multiple MCP servers can provide capabilities to one LangGraph application.

## 17. Interview Questions and Answers

### Q1. What is LangGraph?

**Answer:** LangGraph is a framework for building stateful, controllable AI workflows using graphs. It supports nodes, edges, conditional routing, checkpointing, and human-in-the-loop execution.

### Q2. Why integrate MCP with LangGraph?

**Answer:** MCP provides standardized access to external tools and services, while LangGraph manages the AI agent's workflow and state. Together, they help build reusable and controllable AI applications.

### Q3. What is a StateGraph?

**Answer:** `StateGraph` is used to define a graph-based workflow. It contains nodes, edges, and state that determine how the application executes.

### Q4. What is a node in LangGraph?

**Answer:** A node is a function or operation that performs a particular task within a graph, such as calling an LLM, executing a tool, or validating information.

### Q5. What is an edge?

**Answer:** An edge defines the connection between graph nodes and determines where execution moves next.

### Q6. What is a conditional edge?

**Answer:** A conditional edge selects the next node based on a condition or routing function. It is useful when an agent needs to make decisions during execution.

### Q7. What is ToolNode?

**Answer:** `ToolNode` is a LangGraph component that executes tools requested by an LLM. It can execute LangChain-compatible tools, including tools adapted from MCP servers.

### Q8. What is tools_condition?

**Answer:** `tools_condition` checks whether the latest AI message contains a tool call and routes execution accordingly.

### Q9. What is state management in LangGraph?

**Answer:** State management involves storing and updating information throughout graph execution. It allows different nodes to access messages, tool results, and intermediate data.

### Q10. Can LangGraph connect to multiple MCP servers?

**Answer:** Yes. An application can connect to multiple MCP servers, discover their tools, and make those tools available within a LangGraph workflow.

### Q11. What is human-in-the-loop in LangGraph?

**Answer:** Human-in-the-loop allows a workflow to pause for human review or approval before continuing. It is particularly useful for sensitive tool operations.

### Q12. What is the difference between LangChain and LangGraph?

**Answer:** LangChain provides components for building LLM applications and agents. LangGraph provides explicit graph-based workflow control, state management, and conditional execution for more complex applications.

## 18. Further Reading

- [Official LangGraph Documentation](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)
- [LangGraph Quickstart](https://docs.langchain.com/oss/python/langgraph/quickstart)
- [LangGraph MCP Integration Reference](https://reference.langchain.com/python/langchain-mcp-adapters)
- [Official MCP Documentation](https://modelcontextprotocol.io/)

---

## Next Topic

**23. MCP Server Security**

File name: `23-mcp-server-security.md`

In the next topic, we will explore MCP security concepts, common vulnerabilities, secure tool execution, permission management, and best practices for protecting MCP servers.
