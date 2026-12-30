# 02. Why Do We Need MCP?

## 1. Introduction

AI models such as GPT and Claude can understand questions, generate text, write code, and solve problems.

However, an AI model cannot automatically access every external system, database, file, or application.

To interact with these external systems, AI applications need integrations.

**MCP provides a standardised way to connect AI applications with external tools and data sources.**

## 2. Problems Before MCP

Before MCP, developers often created separate integrations for different services.

For example, imagine building an AI assistant that connects to:

- GitHub
- Google Drive
- PostgreSQL
- Slack
- External APIs

Each integration could require its own communication logic, authentication, and tool-handling implementation.

This creates several problems.

### A. Multiple Custom Integrations

Developers need to write different integration code for different services.

### B. Difficult Maintenance

When an external service changes its API, developers may need to update its integration.

### C. Code Reusability Issues

An integration built for one AI application may require additional work before another application can use it.

### D. Complex Development

Managing multiple tools and their communication separately increases development complexity.

### E. Integration Management

As the number of connected services increases, managing integrations becomes more difficult.

## 3. How MCP Solves These Problems

MCP introduces a common protocol for communication between AI applications and external services.

Instead of building an entirely different communication mechanism for every AI application, developers can implement MCP-compatible servers.

MCP provides several benefits:

### A. Standardised Communication

MCP defines a common way for clients and servers to communicate.

### B. Reusable Integrations

An MCP server can be connected to different compatible AI applications.

### C. Easier Tool Integration

Applications can discover and use tools exposed by MCP servers.

### D. Better Maintainability

Developers can manage external integrations separately from the main AI application.

### E. Flexible Architecture

Different MCP servers can provide different capabilities, such as database access, file operations, and API integration.

## 4. Real-World Example

Imagine you are building an AI-powered personal assistant.

You want it to:

1. Read files from your computer.
2. Search GitHub repositories.
3. Retrieve information from a database.
4. Search the internet.

### Without MCP

You may need to implement and maintain separate custom integrations for each service.

### With MCP

You can connect the AI application to multiple MCP servers.

For example:

| MCP Server | Responsibility |
|---|---|
| Filesystem Server | Access permitted files |
| GitHub Server | Interact with GitHub |
| Database Server | Retrieve database information |
| Search Server | Search external information |

The AI application communicates with these servers through MCP.

## 5. Benefits of MCP

- Standardised communication.
- Reusable integrations.
- Reduced integration complexity.
- Separation of application and service logic.
- Easier connection to external tools and data.
- Support for multiple MCP servers.
- Better organisation of AI application architecture.

## 6. Important Point

MCP does not eliminate the need for APIs or custom business logic.

Instead, it provides a standard protocol that makes connecting AI applications to external capabilities easier and more consistent.

## 7. Key Takeaways

- AI models need integrations to interact with external systems.
- Traditional integrations often require separate implementation logic.
- MCP provides a standard communication protocol.
- MCP servers expose capabilities that compatible clients can discover and use.
- MCP makes integrations more reusable and easier to manage.

**Remember:** MCP is needed to simplify and standardise how AI applications connect with external tools, services, and data sources.
