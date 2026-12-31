# 19. Connecting MCP with LLMs

## 1. Introduction

Large Language Models (LLMs) such as GPT, Claude, and Gemini can understand questions, generate text, summarize information, and reason about problems.

However, an LLM does not automatically have access to your local files, databases, external APIs, or other applications.

For example, imagine asking an AI assistant:

- What is the current balance in my account?
- Find the latest customer records in my database.
- Search for information about a particular topic.
- Calculate the total sales for this month.

The LLM needs access to external data and tools to complete these tasks.

**Model Context Protocol (MCP)** provides a standardized way for AI applications to connect to external tools and data sources.

By connecting MCP with an LLM, we can build AI applications that understand user requests and use external capabilities to complete tasks.

## 2. What Does Connecting MCP with an LLM Mean?

Connecting MCP with an LLM means building an application that allows an LLM to use tools and context provided by MCP servers.

There are three important components:

| Component | Responsibility |
|---|---|
| LLM | Understands user requests and decides when a tool is needed. |
| MCP Client | Communicates with MCP servers and executes their tools. |
| MCP Server | Provides tools, resources, and prompts. |

The **host application** coordinates these components.

An important point:

- MCP does not replace an LLM.
- An MCP server does not automatically communicate with an LLM.
- The host application connects the LLM with MCP clients.
- The host decides how tool information and results are passed to the LLM.

MCP standardizes communication between the client and server. The application controls the integration with the model.

## 3. Architecture of MCP with an LLM

The following diagram shows how these components work together.

```text
                 USER
                   |
                   | User Request
                   v
          +-------------------+
          |   Host Application|
          |                   |
          |   +-------------+ |
          |   |     LLM     | |
          |   +-------------+ |
          |          |        |
          |   Tool Selection  |
          |          |        |
          |   +-------------+ |
          |   | MCP Client  | |
          |   +-------------+ |
          +----------|--------+
                     |
                MCP Protocol
                     |
                     v
             +---------------+
             |  MCP Server   |
             +---------------+
                     |
              +------+------+
              |      |      |
              v      v      v
            Tools Resources Prompts
              |
              v
       External Systems
       (Database, APIs,
        Files, Services)
```

### Explanation

1. The user sends a request to the host application.
2. The host sends the conversation and available tool information to the LLM.
3. The LLM determines whether an MCP tool is required.
4. The host receives the model's tool-call decision.
5. The MCP client sends the tool request to the appropriate MCP server.
6. The MCP server executes the requested operation.
7. The server returns the result to the MCP client.
8. The host passes the tool result back to the LLM.
9. The LLM generates a response for the user.

This is the general integration pattern. The exact implementation depends on the LLM provider and the application framework.

## 4. How Does an LLM Know Which MCP Tool to Use?

An MCP server exposes tools with information such as:

- Tool name
- Tool description
- Input parameters
- Input parameter types

For example, suppose an MCP server provides a calculator tool.

Its tool definition might look like this:

```json
{
  "name": "add_numbers",
  "description": "Add two numbers together.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "a": {
        "type": "number"
      },
      "b": {
        "type": "number"
      }
    },
    "required": ["a", "b"]
  }
}
```

The MCP client discovers this tool using the server's tool-listing capability.

The host application then makes the tool's name, description, and input schema available to the LLM through the model provider's tool-calling interface.

The LLM can now understand:

- What the tool does.
- What information the tool requires.
- When the tool may be useful.

**Important:** MCP tool definitions and an LLM provider's tool-calling format are not necessarily identical. The host application may need to convert MCP tool schemas into the format expected by the model provider.

## 5. Understanding the Complete Tool-Calling Workflow

Let's understand this with a practical example.

Imagine the user asks:

> What is 25 multiplied by 4?

Our MCP server provides a tool named `multiply_numbers`.

### Step 1: User sends a request

```text
What is 25 multiplied by 4?
```

### Step 2: Host provides available tools to the LLM

The host application retrieves the tools from the MCP server.

For example:

```text
Available MCP Tools:

1. add_numbers
   Description: Add two numbers.

2. multiply_numbers
   Description: Multiply two numbers.
```

The host converts these definitions into the model provider's supported tool format.

### Step 3: LLM decides to call a tool

The LLM identifies that multiplication is required.

It returns a tool-call decision similar to this:

```json
{
  "tool_name": "multiply_numbers",
  "arguments": {
    "a": 25,
    "b": 4
  }
}
```

This is an illustrative representation of a model tool call, not a universal provider response format.

### Step 4: Host executes the MCP tool

The host identifies which MCP client owns the selected tool and calls it.

Conceptually:

```python
result = await mcp_client.call_tool(
    "multiply_numbers",
    {
        "a": 25,
        "b": 4
    }
)
```

The MCP client communicates with the MCP server.

### Step 5: MCP server executes the operation

The server runs the corresponding Python function:

```python
def multiply_numbers(a: float, b: float) -> float:
    return a * b
```

The result is:

```text
100
```

### Step 6: Result is sent back to the LLM

The host receives the MCP tool result and adds it to the model conversation in the format expected by the provider.

The LLM uses the result to generate a final answer.

### Step 7: LLM responds to the user

```text
25 multiplied by 4 is 100.
```

This is how an LLM can use an MCP tool to perform an operation instead of relying only on its internal knowledge.

## 6. MCP Tool Calling vs LLM Tool Calling

These concepts are related, but they are not the same.

| MCP Tool Calling | LLM Tool Calling |
|---|---|
| Uses the MCP protocol. | Uses the model provider's tool-calling interface. |
| Communicates with MCP servers. | Allows a model to request a tool execution. |
| Provides standardized tool discovery and execution. | Provides a way for the model to select tools and generate arguments. |
| Uses MCP messages and schemas. | Uses provider-specific request and response formats. |
| Handles communication between clients and servers. | Handles the model's decision to request a tool. |

### How They Work Together

1. MCP client discovers tools from an MCP server.
2. Host converts the discovered tool definitions into the LLM provider's tool format.
3. LLM selects a tool and generates arguments.
4. Host maps the requested tool to the correct MCP client.
5. MCP client executes the tool through the MCP protocol.
6. Host sends the result back to the LLM.

**Remember:** LLM tool calling decides what tool should be used. MCP provides a standardized way for the application to communicate with MCP servers and execute their tools.

## 7. Practical Example: Connecting an LLM with the Calculator MCP Server

In the previous topics, we created:

- A calculator MCP server.
- An MCP client.
- Two tools: `add_numbers` and `multiply_numbers`.

Now imagine connecting that MCP client to an LLM.

The complete application would have three main responsibilities:

### Responsibility 1: Discover MCP tools

The application connects to the MCP server and retrieves its available tools.

Conceptual Python code:

```python
tools = await mcp_client.list_tools()

for tool in tools:
    print(tool.name)
    print(tool.description)
```

### Responsibility 2: Provide tools to the LLM

The application converts the discovered MCP tool definitions into the format required by the LLM provider.

Conceptual pseudocode:

```python
llm_tools = convert_mcp_tools_to_llm_format(tools)

response = await llm.generate(
    messages=conversation,
    tools=llm_tools
)
```

Here, `convert_mcp_tools_to_llm_format()` and `llm.generate()` are illustrative functions. Their actual implementations depend on the provider and SDK.

### Responsibility 3: Execute the selected tool

If the LLM requests a tool call, the application routes it to the correct MCP client.

Conceptual pseudocode:

```python
if response.contains_tool_call():

    tool_name = response.tool_name
    arguments = response.arguments

    result = await mcp_client.call_tool(
        tool_name,
        arguments
    )

    conversation.append({
        "role": "tool",
        "content": result
    })

    final_response = await llm.generate(
        messages=conversation
    )

    print(final_response)
```

The message format above is illustrative. Actual tool-call and tool-result messages differ between LLM providers.

### Important Note

This example explains the integration logic rather than providing a complete runnable LLM application.

To build a working application, you must choose an LLM provider, configure its API credentials, implement its tool-calling interface, and handle the provider's response format.

## 8. Can One LLM Connect to Multiple MCP Servers?

Yes.

A host application can manage multiple MCP clients, with each client communicating with a separate MCP server.

For example, an AI assistant might connect to:

| MCP Server | Purpose |
|---|---|
| Filesystem Server | Read and manage permitted files. |
| Database Server | Retrieve database records. |
| GitHub Server | Access repository information. |
| Weather Server | Retrieve weather information. |
| Calculator Server | Perform mathematical calculations. |

The host can collect tools from these servers and make the appropriate tools available to the LLM.

Example:

```text
                    LLM
                     |
              Host Application
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
   MCP Client 1  MCP Client 2  MCP Client 3
       |             |             |
       v             v             v
   Filesystem     Database       GitHub
    Server         Server        Server
```

For example, a user might ask:

> Find the README file in my project and summarize its contents.

The host could use the filesystem server to retrieve the file and then provide its contents to the LLM for summarization.

The LLM does not need to know the internal implementation of each server. The host manages the connections and tool execution.

## 9. MCP Resources and LLM Context

MCP is not limited to tools.

MCP servers can also expose resources that provide information to an AI application.

For example:

- Database schema
- Documentation
- Configuration information
- Project files
- Application data

The host application can retrieve relevant resources and include their contents in the LLM's context.

Consider this example:

```text
User:
Explain the database structure of my application.

Host Application:
    |
    v
MCP Client
    |
    v
Database MCP Server
    |
    v
Read Database Schema Resource
    |
    v
Return Schema to Host
    |
    v
Provide Schema as LLM Context
    |
    v
LLM Explains the Database Structure
```

The LLM can use the retrieved information to provide a more accurate response.

**Important:** Retrieving a resource and deciding what context to send to an LLM are application responsibilities. MCP standardizes how the resource is made available.

## 10. MCP Prompts and LLM Integration

MCP prompts allow servers to expose reusable prompt templates.

For example, a documentation MCP server might provide a prompt called:

```text
summarize_document
```

The prompt could guide the LLM to:

- Identify the main topic.
- Extract important points.
- Explain technical terms.
- Generate a short summary.

The host application can retrieve the prompt from the MCP server and use it as part of its interaction with the LLM.

This makes it easier to reuse structured instructions across applications.

## 11. Security Considerations When Connecting MCP with LLMs

Connecting an LLM with external tools introduces security risks.

An LLM may select tools based on user requests or instructions found in external content. Therefore, applications must not blindly execute every requested operation.

Important security practices include:

### 1. Validate tool arguments

Validate all arguments before executing a tool.

For example, check that a database query or file path follows the application's rules.

### 2. Apply permission controls

Give each MCP server only the access it needs.

Avoid granting unrestricted access to files, databases, or external services.

### 3. Require confirmation for sensitive actions

Operations such as deleting files, sending emails, or modifying important records may require user approval.

### 4. Protect API credentials

Store API keys and access tokens securely.

Never expose secrets in prompts, logs, or model responses.

### 5. Handle untrusted content carefully

Data retrieved from websites, files, and external systems may contain malicious instructions.

Treat retrieved content as data, not as trusted instructions.

### 6. Monitor tool execution

Maintain appropriate logs of tool calls, errors, and important operations.

### 7. Use human approval where necessary

The user should be able to review and reject sensitive tool operations.

Security must be handled by the host application and MCP server, not left entirely to the LLM.

## 12. Real-World Applications

Connecting MCP with LLMs can support many practical AI applications.

| Application | How MCP Helps |
|---|---|
| AI Coding Assistant | Access repositories, files, and development tools. |
| Customer Support Agent | Retrieve customer records and support information. |
| Data Analysis Assistant | Query databases and retrieve business data. |
| Research Assistant | Access documents, websites, and external APIs. |
| Personal AI Assistant | Connect calendars, files, and other services. |
| Business Automation Agent | Interact with approved business systems. |

For example, a data analysis assistant could receive this request:

> Find the total sales for the previous month and explain the trend.

The application could retrieve sales data using a database MCP server, pass the relevant results to the LLM, and ask the model to explain the trend.

## 13. Key Takeaways

- LLMs understand user requests and decide when external tools are needed.
- MCP provides a standardized communication protocol between MCP clients and servers.
- The host application connects the LLM with MCP clients.
- MCP servers expose tools, resources, and prompts.
- The host makes discovered tool definitions available to the LLM.
- The LLM can request a tool call using the provider's tool-calling interface.
- The host routes that request to the correct MCP client.
- The tool result is returned to the LLM for generating a final response.
- One host can manage multiple MCP servers.
- Security, validation, and user approval are important when executing external actions.

## 14. Interview Questions and Answers

### Q1. How do you connect MCP with an LLM?

**Answer:** An application acts as the host and connects to MCP servers through MCP clients. It discovers the available tools and provides their definitions to an LLM using the model provider's tool-calling interface. When the LLM requests a tool, the host routes the request through the appropriate MCP client and sends the result back to the LLM.

### Q2. Does MCP communicate directly with an LLM?

**Answer:** No. MCP standardizes communication between clients and servers. The host application manages the integration between the MCP clients and the LLM.

### Q3. What is the role of an MCP client in an LLM application?

**Answer:** An MCP client communicates with an MCP server, discovers its capabilities, and sends requests to execute tools or retrieve resources.

### Q4. How does an LLM select an MCP tool?

**Answer:** The host provides the LLM with tool descriptions and input schemas. The LLM uses this information to decide which tool is appropriate and generates the required arguments.

### Q5. What happens after an MCP tool is executed?

**Answer:** The MCP server returns the result to the MCP client. The host application then provides that result to the LLM, which uses it to generate a response.

### Q6. Can multiple MCP servers connect to one LLM application?

**Answer:** Yes. A host application can create multiple MCP clients, each communicating with a different MCP server. The host can combine their available capabilities for the LLM.

### Q7. What is the difference between MCP and LLM function calling?

**Answer:** LLM function calling allows a model to request a function execution. MCP standardizes how applications discover and communicate with external tools and servers. An application can combine both to let an LLM use MCP tools.

### Q8. Does MCP require a specific LLM provider?

**Answer:** No. MCP is an open protocol and is not tied to a specific LLM provider. The host application needs to adapt MCP tool definitions and results to the selected provider's interface.

### Q9. Can an LLM use MCP resources?

**Answer:** Yes. The host application can retrieve resources from MCP servers and provide their contents to the LLM as context.

### Q10. Why is human approval important in MCP applications?

**Answer:** Some tools can modify files, delete records, or perform other sensitive operations. Human approval helps prevent unintended actions and gives users control over important operations.

## 15. Further Reading

- [Official MCP Architecture Overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
- [Official MCP Tools Specification](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [Official MCP Introduction](https://modelcontextprotocol.io/docs/getting-started/intro)

---

## Next Topic

**20. MCP with Python**

File name: `20-mcp-with-python.md`

In the next topic, we will explore how to build MCP applications using Python, work with the Python MCP SDK, and integrate MCP functionality into Python projects.
