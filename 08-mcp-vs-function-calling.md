# 08. MCP vs Function Calling

## 1. Introduction

MCP (Model Context Protocol) and Function Calling are two important concepts used in AI application development.

Both help AI applications interact with external functionality, but they serve different purposes.

- **Function Calling** allows an AI model to request the execution of a function or tool.
- **MCP** provides a standardised protocol for connecting AI applications with external tools, resources, and prompts.

Understanding their differences helps developers design better AI applications.

## 2. What Is Function Calling?

Function Calling is a capability that allows an AI model to identify when a function should be executed and generate the required arguments.

The application receives the model's function call request and executes the function.

### Example

Imagine building a weather AI assistant.

The user asks:

"What is the weather in Bangalore?"

The AI model may request a function called:

`get_weather(city="Bangalore")`

The application executes the function and retrieves weather information.

The result is then provided to the AI model to generate a response.

### Function Calling Workflow

1. The user sends a request.
2. The application provides available function definitions to the AI model.
3. The model selects an appropriate function.
4. The model generates the function arguments.
5. The application executes the function.
6. The result is returned to the model.
7. The model generates the final response.

## 3. What Is MCP?

MCP stands for Model Context Protocol.

It is an open protocol that standardises communication between AI applications and external tools or data sources.

MCP follows a Host-Client-Server architecture.

An MCP Server can expose:

- Tools
- Resources
- Prompts

An MCP Client can discover these capabilities and communicate with the server using the MCP protocol.

### Example

Imagine an AI assistant that needs to:

- Search GitHub repositories.
- Read local files.
- Retrieve database records.

Instead of implementing every service integration separately inside the AI application, you can connect compatible MCP servers.

These servers expose the required capabilities to the AI application.

## 4. Key Differences Between MCP and Function Calling

| Feature | Function Calling | MCP |
|---|---|---|
| Main purpose | Request function execution | Standardise AI integrations |
| Primary role | Model-to-application tool interaction | Client-server communication |
| Architecture | Depends on implementation | Host-client-server |
| Tool definitions | Provided to the model | Exposed by MCP servers |
| Tool discovery | Application-defined or provider-supported | Standardised protocol methods |
| Communication | Depends on the AI provider and application | JSON-RPC 2.0 |
| Resources | Not a built-in general primitive | Supported |
| Prompts | Provider/application-dependent | Supported |
| Reusability | Depends on implementation | MCP servers can be reused by compatible clients |
| External execution | Application executes the function | MCP server handles the tool operation |

## 5. How Function Calling Works

Consider a calculator AI assistant.

The user asks:

"Calculate 25 multiplied by 4."

The AI model identifies that a calculator function is required.

It generates a function call:

```python
multiply(a=25, b=4)
```

The application executes the function:

```python
def multiply(a, b):
    return a * b

result = multiply(25, 4)

print(result)
```

Output:

```text
100
```

The application can then provide the result to the AI model.

## 6. How MCP Works

Now imagine providing the same calculator functionality through MCP.

An MCP Server exposes a tool called `multiply`.

The MCP Client discovers the available tool and sends a request when the AI application needs it.

The MCP Server executes the operation and returns the result.

### MCP Workflow

```text
USER
  |
  v
AI APPLICATION
  |
  v
AI MODEL
  |
  v
MCP CLIENT
  |
  v
MCP SERVER
  |
  v
MULTIPLY TOOL
  |
  v
RESULT: 100
```

## 7. Can MCP and Function Calling Work Together?

Yes.

MCP and Function Calling are complementary technologies.

An AI application can discover tools from MCP servers and provide their definitions to an AI model using the model provider's tool-calling interface.

The model can then request a tool call, and the application can route that request to the appropriate MCP server.

### Combined Workflow

1. The MCP Client discovers available tools.
2. The AI application provides suitable tool definitions to the model.
3. The model selects a tool and generates arguments.
4. The application receives the tool call.
5. The application sends the request to the MCP Server.
6. The server executes the requested operation.
7. The result is returned to the application.
8. The application provides the result to the model.

## 8. When Should You Use Function Calling?

Use Function Calling when:

- Building an AI application with a small set of functions.
- Integrating tools directly into an application.
- Implementing custom tool execution logic.
- Working with an LLM provider's tool-calling capabilities.

## 9. When Should You Use MCP?

Use MCP when:

- Connecting AI applications with multiple external services.
- Building reusable tool integrations.
- Sharing capabilities across compatible AI applications.
- Standardising tool discovery and communication.
- Working with tools, resources, and prompts.

## 10. Important Points

- Function Calling allows models to request function execution.
- MCP standardises communication between AI clients and servers.
- Function Calling does not require MCP.
- MCP does not replace Function Calling.
- MCP tools can be used through an AI application's function-calling workflow.
- Both can work together in modern AI applications.

## 11. Key Takeaways

- Function Calling focuses on how an AI model requests a function.
- MCP focuses on how AI applications connect with external capabilities.
- Function Calling handles model-to-tool requests.
- MCP provides standardised client-server communication.
- MCP supports tools, resources, and prompts.
- Both technologies can be integrated into the same AI application.

## 12. Conclusion

Function Calling and MCP solve different parts of AI tool integration.

Function Calling allows an AI model to request the execution of functions, while MCP provides a standardised way to discover and communicate with external capabilities.

**Remember:** Function Calling lets the model request a tool; MCP provides a standard way for the application to connect to and use external tools.
