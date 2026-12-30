# 01. What Is MCP (Model Context Protocol)?

## 1. Definition

**MCP (Model Context Protocol)** is an open protocol that allows AI applications to connect with external tools, data sources, and services in a standardised way.

It helps AI models interact with external systems instead of relying only on the information they learned during training.

MCP was introduced by Anthropic in November 2024.

## 2. Why Was MCP Introduced?

Before MCP, connecting AI applications to different external tools often required custom integrations.

For example:

- Connecting an AI application to a database required a specific integration.
- Connecting it to GitHub required another integration.
- Connecting it to local files required a different implementation.

This made integrations difficult to manage and reuse.

MCP provides a common protocol for these connections.

## 3. How Does MCP Work?

MCP follows a client-server architecture.

An AI application can use an MCP client to communicate with an MCP server.

The MCP server exposes capabilities such as tools, resources, and prompts.

### Basic Workflow

1. An AI application connects to an MCP server.
2. The server provides information about its available capabilities.
3. The AI application can discover available tools and resources.
4. When needed, the application requests a tool operation.
5. The MCP server executes the requested operation.
6. The result is returned to the AI application.

## 4. Real-World Example

Imagine you have an AI assistant that needs to read information from a database.

Without MCP:

- You need to build a custom database integration.
- You need to manage the communication between the AI application and database.

With MCP:

- You create or connect to an MCP server.
- The server exposes database operations as MCP tools.
- The AI application can discover and use those tools through MCP.

For example, an MCP server could expose:

- `get_customer_details`
- `search_products`
- `get_order_status`

The AI application can use these tools when required.

## 5. Where Is MCP Used?

MCP can be used to connect AI applications with:

- Databases
- File systems
- GitHub
- External APIs
- Search engines
- Development tools
- Business applications

## 6. Key Takeaways

- MCP stands for Model Context Protocol.
- It is an open protocol for connecting AI applications with external systems.
- It standardises communication between clients and servers.
- It supports tools, resources, and prompts.
- It makes integrations more reusable and manageable.
- MCP does not replace LLMs or APIs; it provides a standard way for AI applications to interact with external capabilities.

## 7. Important Point

**MCP is like a standard communication layer between AI applications and external tools or data sources.**

It helps different AI applications and services communicate using a common protocol.
