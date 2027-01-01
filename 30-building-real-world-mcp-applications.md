# Building Real-World MCP Applications

## 1. Introduction

So far, we have learned the fundamentals of Model Context Protocol (MCP), including:

- MCP architecture.
- Hosts, clients, and servers.
- Tools, resources, and prompts.
- MCP transports and lifecycle.
- Building MCP servers and clients.
- Connecting MCP with LLMs.
- Integrating MCP with LangChain and LangGraph.
- Database integration.
- External API integration.
- Security and testing.

Now it is time to apply these concepts by building real-world MCP applications.

**Building a real-world MCP application** means creating an application where AI models can interact with external systems, databases, APIs, and other services through MCP.

Instead of building an AI application that only generates text, we can build applications that retrieve information and perform useful operations.

For example:

- An AI customer support assistant.
- An AI database assistant.
- An AI weather assistant.
- An AI research assistant.
- An AI email assistant.
- An AI developer assistant.

## 2. What Makes an MCP Application Real-World Ready?

A basic MCP server may expose a single tool.

However, a real-world application usually requires multiple components working together.

### Important Components

| Component | Purpose |
|---|---|
| LLM | Understands user requests and generates responses |
| MCP Host | Provides the AI application environment |
| MCP Client | Communicates with MCP servers |
| MCP Server | Exposes tools, resources, and prompts |
| Database | Stores application information |
| External APIs | Provide external services and information |
| Authentication | Verifies users and applications |
| Authorization | Controls access to operations |
| Logging | Records application activity |
| Evaluation | Measures application quality |

### Example Architecture

```text
                  User
                    |
                    v
              AI Application
                    |
                    v
                 LLM
                    |
             Tool Selection
                    |
                    v
                MCP Host
                    |
                MCP Client
                    |
          +---------+---------+
          |         |         |
          v         v         v
       MCP       MCP       MCP
      Server 1  Server 2  Server 3
          |         |         |
          v         v         v
       Database  External   Internal
                  APIs      Services
          |         |         |
          +---------+---------+
                    |
                    v
              Tool Results
                    |
                    v
                 LLM
                    |
                    v
              User Response
```

The AI application coordinates the model and MCP clients. The MCP servers expose the capabilities that the application can use.

## 3. Application 1: AI Weather Assistant

<AsyncImage query="modern AI weather assistant application dashboard weather forecast interface" aspectRatio="16:9"/>

### Problem Statement

Users often need weather information such as:

- Current temperature.
- Weather conditions.
- Humidity.
- Wind speed.
- Weather forecasts.

A traditional weather application requires users to search for a location and navigate through different screens.

An AI weather assistant allows users to ask questions naturally.

### Example User Request

"What is the current weather in Bengaluru?"

### Technology Stack

- Python
- MCP Python SDK
- HTTPX
- Weather API
- LLM
- Streamlit (optional frontend)

### Available MCP Tools

```text
get_current_weather(city)
get_weather_forecast(city, days)
```

### Architecture

```text
             User
               |
               v
        AI Weather Assistant
               |
               v
              LLM
               |
               v
          MCP Client
               |
               v
       Weather MCP Server
               |
               v
           Weather API
               |
               v
         Weather Results
```

### Working Process

1. User asks about the weather.
2. The LLM identifies the required information.
3. The MCP client calls the weather tool.
4. The MCP server sends a request to the weather API.
5. The API returns weather information.
6. The MCP server returns the result.
7. The LLM generates a natural-language response.

### Example Response

```text
Current weather in Bengaluru:

Temperature: 27°C
Condition: Cloudy
Humidity: 65%
Wind Speed: 12 km/h
```

### Learning Outcomes

- External API integration.
- Asynchronous HTTP requests.
- MCP tool creation.
- Tool discovery and execution.
- Handling API errors.

## 4. Application 2: AI Database Assistant

<AsyncImage query="AI database assistant SQL analytics dashboard modern interface" aspectRatio="16:9"/>

### Problem Statement

Companies store large amounts of information in databases.

Employees may need to search for records, retrieve reports, or understand business data.

An AI database assistant allows users to ask questions using natural language.

### Example User Requests

- Show all employees in the Engineering department.
- Find employee details using employee ID.
- How many employees work in Data Science?
- Show the average salary by department.

### Technology Stack

- Python
- MCP Python SDK
- SQLite or PostgreSQL
- SQL
- LLM
- LangChain (optional)

### Available MCP Tools

```text
get_employee_by_id(employee_id)
get_employees_by_department(department)
get_employee_count()
get_average_salary(department)
```

### Architecture

```text
                User
                  |
                  v
          AI Database Assistant
                  |
                  v
                 LLM
                  |
                  v
              MCP Client
                  |
                  v
          Database MCP Server
                  |
                  v
              SQL Queries
                  |
                  v
               Database
                  |
                  v
             Query Results
```

### Working Process

1. The user asks a database-related question.
2. The LLM identifies the required operation.
3. The MCP client calls an appropriate tool.
4. The MCP server validates the arguments.
5. The server executes a parameterized SQL query.
6. The database returns the result.
7. The AI generates a response.

### Example

User:

"How many employees are in Engineering?"

Tool call:

```json
{
  "department": "Engineering"
}
```

Tool:

```text
get_employees_by_department
```

AI response:

```text
There are 2 employees in the Engineering department.
```

### Learning Outcomes

- Database connectivity.
- SQL queries.
- MCP database tools.
- Input validation.
- Database security.
- Structured data retrieval.

## 5. Application 3: AI Customer Support Assistant

<AsyncImage query="AI customer support chatbot dashboard customer service interface" aspectRatio="16:9"/>

### Problem Statement

Customer support teams handle many requests related to:

- Order status.
- Refunds.
- Delivery information.
- Product details.
- Complaints.
- Support tickets.

An AI customer support assistant can retrieve information and help customers with common requests.

### Example User Request

"Can you check the status of my order?"

### Technology Stack

- Python
- MCP Python SDK
- PostgreSQL
- Customer support API
- LLM
- FastAPI
- React or Streamlit

### Available MCP Tools

```text
get_customer_details(customer_id)
get_order_status(order_id)
get_product_details(product_id)
create_support_ticket(customer_id, issue)
```

### Architecture

```text
                Customer
                    |
                    v
          Customer Support AI
                    |
                    v
                   LLM
                    |
                    v
                MCP Client
                    |
                    v
          Customer Support MCP
                    |
             +------+------+
             |             |
             v             v
          Database     Support API
             |             |
             +------+------+
                    |
                    v
              Tool Results
                    |
                    v
              AI Response
```

### Working Process

1. The customer asks about an order.
2. The AI identifies the required information.
3. The MCP client invokes the order-status tool.
4. The MCP server checks authorization.
5. The server retrieves order information.
6. The result is returned to the AI application.
7. The AI explains the order status.

### Example Response

```text
Your order #1001 has been shipped.

Current Status: In Transit
Expected Delivery: [delivery date]
```

### Important Security Consideration

A customer must not be able to retrieve another customer's private information.

The MCP server should verify the authenticated user's permissions before returning customer or order records.

### Learning Outcomes

- Database and API integration.
- Authentication and authorization.
- Customer data protection.
- Tool execution.
- Error handling.

## 6. Application 4: AI Email Assistant

<AsyncImage query="AI email assistant inbox dashboard email composition interface" aspectRatio="16:9"/>

### Problem Statement

People receive many emails every day.

Managing emails manually can take time.

An AI email assistant can help users search, summarize, and organize their emails.

### Example User Requests

- Find emails from my manager.
- Summarize unread emails.
- Search emails containing interview invitations.
- Draft a reply to an email.

### Technology Stack

- Python
- MCP Python SDK
- Gmail API or Microsoft Graph API
- OAuth 2.0
- LLM
- FastAPI or Streamlit

### Available MCP Tools

```text
search_emails(query)
get_email_details(email_id)
summarize_email(email_id)
draft_email_reply(email_id, message)
send_email(recipient, subject, body)
```

### Architecture

```text
                User
                  |
                  v
            AI Email App
                  |
                  v
                 LLM
                  |
                  v
              MCP Client
                  |
                  v
             Email MCP Server
                  |
                  v
              Email API
                  |
                  v
              Email Account
```

### Working Process

1. The user asks the assistant to search emails.
2. The LLM identifies the required operation.
3. The MCP client invokes `search_emails`.
4. The MCP server calls the email API.
5. The API returns matching messages.
6. The AI summarizes the results.

### Important Security Consideration

Reading an email and sending an email are different operations.

Sending an email changes the external system.

Therefore, the application should require appropriate authorization and user confirmation before sending messages.

### Learning Outcomes

- OAuth authentication.
- External API integration.
- Email search and retrieval.
- Tool permissions.
- Handling sensitive information.
- Confirmation before sensitive actions.

## 7. Application 5: AI Research Assistant

<AsyncImage query="AI research assistant web research sources summarization dashboard" aspectRatio="16:9"/>

### Problem Statement

Researchers and developers often need information from multiple sources.

Manually searching, collecting, and summarizing information can be time-consuming.

An AI research assistant can retrieve information from external services and organize the results.

### Example User Request

"Research recent developments in large language models and summarize the findings."

### Technology Stack

- Python
- MCP Python SDK
- Search API
- LLM
- LangChain
- Vector database (optional)

### Available MCP Tools

```text
search_web(query)
get_webpage_content(url)
search_documents(query)
save_research_notes(topic, content)
```

### Architecture

```text
                 User
                   |
                   v
           AI Research Assistant
                   |
                   v
                  LLM
                   |
                   v
               MCP Client
                   |
                   v
            Research MCP Server
                   |
             +-----+------+
             |            |
             v            v
          Search API  Document Store
             |            |
             +-----+------+
                   |
                   v
             Research Data
                   |
                   v
              LLM Summary
                   |
                   v
               User
```

### Working Process

1. The user submits a research question.
2. The LLM identifies the required search operation.
3. The MCP client calls the search tool.
4. The MCP server retrieves relevant information.
5. The AI processes the retrieved results.
6. The assistant generates a summary with source references.

### Learning Outcomes

- Search API integration.
- Retrieval workflows.
- Document processing.
- Tool calling.
- Source attribution.
- Handling untrusted external content.

## 8. Application 6: AI E-commerce Assistant

<AsyncImage query="AI ecommerce shopping assistant product recommendation web application interface" aspectRatio="16:9"/>

### Problem Statement

E-commerce users often need help finding products, checking availability, and tracking orders.

An AI e-commerce assistant can simplify these operations.

### Example User Requests

- Find laptops under ₹60,000.
- Check whether a product is available.
- Show my recent orders.
- Track my order.

### Technology Stack

- Python
- MCP Python SDK
- PostgreSQL
- E-commerce API
- LLM
- React or Streamlit

### Available MCP Tools

```text
search_products(query, max_price)
get_product_details(product_id)
check_inventory(product_id)
get_order_status(order_id)
```

### Architecture

```text
                User
                  |
                  v
           AI Shopping Assistant
                  |
                  v
                 LLM
                  |
                  v
              MCP Client
                  |
                  v
           E-commerce MCP Server
                  |
             +----+----+
             |         |
             v         v
          Database  Store API
             |         |
             +----+----+
                  |
                  v
             Product Data
                  |
                  v
              AI Response
```

### Learning Outcomes

- Product search.
- Database integration.
- API integration.
- Filtering and sorting.
- Inventory retrieval.
- User authorization.

## 9. Application 7: AI Developer Assistant

<AsyncImage query="AI coding developer assistant programming IDE dashboard" aspectRatio="16:9"/>

### Problem Statement

Developers frequently work with:

- GitHub repositories.
- Source code.
- Issues.
- Pull requests.
- Documentation.
- Development tools.

An AI developer assistant can connect to these services and help developers complete tasks.

### Example User Requests

- Find open issues in my repository.
- Search for a function in the codebase.
- Summarize a pull request.
- Explain a project structure.
- Retrieve repository information.

### Technology Stack

- Python
- MCP Python SDK
- GitHub API
- Git
- LLM
- IDE integration

### Available MCP Tools

```text
search_repositories(query)
get_repository_details(owner, repo)
list_issues(owner, repo)
get_pull_request(owner, repo, pull_number)
```

### Architecture

```text
                 Developer
                     |
                     v
             AI Developer Assistant
                     |
                     v
                    LLM
                     |
                     v
                 MCP Client
                     |
                     v
              Developer MCP Server
                     |
                     v
                 GitHub API
                     |
                     v
             Repository Information
```

### Learning Outcomes

- GitHub API integration.
- Developer workflow automation.
- Repository information retrieval.
- Authentication.
- Tool permissions.

## 10. Application 8: AI Document Management Assistant

<AsyncImage query="AI document management assistant PDF document search dashboard" aspectRatio="16:9"/>

### Problem Statement

Organizations store information in many documents, including:

- PDF files.
- Word documents.
- Reports.
- Policies.
- Technical documentation.
- Research papers.

Finding relevant information manually can be difficult.

An AI document management assistant can help users search and retrieve information from documents.

### Technology Stack

- Python
- MCP Python SDK
- Document processing libraries
- Embeddings
- ChromaDB or another vector database
- LLM
- RAG

### Available MCP Tools

```text
search_documents(query)
get_document_details(document_id)
retrieve_document_sections(document_id)
```

### Available MCP Resources

```text
documents://company/policies
documents://company/documentation
```

### Architecture

```text
                  User
                    |
                    v
          AI Document Assistant
                    |
                    v
                   LLM
                    |
                    v
                MCP Client
                    |
                    v
           Document MCP Server
                    |
                    v
             Retrieval System
                    |
              +-----+-----+
              |           |
              v           v
          Embeddings  Vector Database
              |           |
              +-----+-----+
                    |
                    v
             Relevant Documents
                    |
                    v
               AI Response
```

### Working Process

1. User asks a document-related question.
2. The LLM identifies the search requirement.
3. The MCP client calls the document-search tool.
4. The MCP server retrieves relevant document sections.
5. The retrieved content is returned to the AI application.
6. The LLM generates an answer using the retrieved information.

### Learning Outcomes

- RAG integration.
- Vector databases.
- Document processing.
- Semantic search.
- MCP resources and tools.
- Source-based responses.

## 11. Designing a Real-World MCP Project

Before writing code, define the project requirements.

A good development process includes the following stages.

### Stage 1: Identify the Problem

Understand what problem the application should solve.

Example:

An AI customer support assistant should help customers retrieve order information and create support tickets.

### Stage 2: Define Functional Requirements

Identify the features.

Example:

- Search customer information.
- Retrieve order status.
- Search product details.
- Create support tickets.

### Stage 3: Choose the Technology Stack

Select the required technologies.

Example:

| Layer | Technology |
|---|---|
| Programming | Python |
| MCP | MCP Python SDK |
| Backend | FastAPI |
| Database | PostgreSQL |
| AI Model | OpenAI-compatible LLM |
| External Services | Customer support API |
| Frontend | React |
| Testing | Pytest and MCP Inspector |

The technology stack depends on project requirements.

### Stage 4: Design the MCP Tools

Define the operations that the MCP server should expose.

Example:

```text
get_customer_details(customer_id)
get_order_status(order_id)
search_products(query)
create_support_ticket(customer_id, issue)
```

Each tool should have:

- A clear name.
- A useful description.
- A defined input schema.
- Input validation.
- Controlled access.
- Predictable results.

### Stage 5: Build the MCP Server

Implement the tools and connect them to databases or external services.

### Stage 6: Test with MCP Inspector

Check:

- Server startup.
- Tool discovery.
- Input validation.
- Tool execution.
- Error handling.
- Resource and prompt behavior.

### Stage 7: Integrate the LLM

Connect the MCP client to an AI application.

The application should allow the LLM to discover and use the available MCP tools.

### Stage 8: Build the Frontend

Create an interface where users can submit questions and view responses.

### Stage 9: Add Security

Implement:

- Authentication.
- Authorization.
- Input validation.
- Secret management.
- Access restrictions.
- Audit logging.

### Stage 10: Deploy and Monitor

Deploy the application and monitor:

- Server availability.
- API failures.
- Tool execution time.
- Model performance.
- Database performance.
- Security events.

## 12. Project Folder Structure

A real-world MCP application should have a clean and maintainable structure.

Example:

```text
ai-customer-support/
│
├── app/
│   │
│   ├── mcp_servers/
│   │   ├── customer_server.py
│   │   ├── order_server.py
│   │   └── product_server.py
│   │
│   ├── services/
│   │   ├── customer_service.py
│   │   ├── order_service.py
│   │   └── product_service.py
│   │
│   ├── database/
│   │   ├── connection.py
│   │   └── models.py
│   │
│   ├── auth/
│   │   └── permissions.py
│   │
│   ├── client/
│   │   └── mcp_client.py
│   │
│   └── config.py
│
├── tests/
│   ├── test_customer.py
│   ├── test_orders.py
│   └── test_mcp_tools.py
│
├── .env.example
├── .gitignore
├── pyproject.toml
├── README.md
└── main.py
```

### Why Use a Modular Structure?

It helps developers:

- Separate responsibilities.
- Reuse business logic.
- Maintain MCP servers independently.
- Test individual components.
- Manage configuration.
- Add new features without changing everything.

For smaller projects, you can start with fewer files and introduce this structure as the application grows.

## 13. Important Production Considerations

Building a working prototype is different from deploying a production application.

Real-world MCP applications need additional considerations.

### 1. Authentication

Verify the identity of users and clients before providing access to protected functionality.

### 2. Authorization

Check whether the user has permission to invoke a particular tool or access specific data.

### 3. Input Validation

Validate all incoming arguments.

Never assume that an LLM will always generate correct or safe inputs.

### 4. Error Handling

Handle:

- Database errors.
- API failures.
- Connection timeouts.
- Invalid requests.
- Tool execution failures.

### 5. Logging and Monitoring

Record important events and monitor application health.

Avoid logging secrets or unnecessary personal information.

### 6. Rate Limiting

Prevent excessive requests to external APIs and internal services.

### 7. Human Approval

Operations that can create significant consequences should require suitable user confirmation.

Examples:

- Sending emails.
- Deleting records.
- Making purchases.
- Issuing refunds.
- Modifying important business information.

### 8. Data Privacy

Protect customer records, credentials, financial information, and other sensitive data.

### 9. Tool Permissions

Expose only the tools required by the application.

Avoid providing unrestricted access to databases, files, or external services.

### 10. Testing

Test both successful and unsuccessful execution paths before deployment.

## 14. Testing Real-World MCP Applications

Testing should cover the entire application rather than only individual MCP tools.

### 1. Unit Testing

Test individual functions and business logic.

Example:

```python
def calculate_total(price, quantity):
    return price * quantity


def test_calculate_total():
    assert calculate_total(100, 3) == 300
```

### 2. Integration Testing

Test communication between:

- MCP client and MCP server.
- MCP server and database.
- MCP server and external API.
- AI application and MCP tools.

### 3. Tool Testing

Use MCP Inspector to verify:

- Tool discovery.
- Input schemas.
- Execution results.
- Error responses.

### 4. Security Testing

Verify that:

- Unauthorized users cannot access protected tools.
- Invalid inputs are rejected.
- Secrets are not exposed.
- Sensitive operations require appropriate permissions.

### 5. AI Evaluation

Evaluate whether the AI application:

- Selects the correct tools.
- Provides correct arguments.
- Uses returned information accurately.
- Avoids unsupported claims.
- Handles tool failures properly.

### 6. Performance Testing

Measure:

- Tool execution time.
- API response time.
- Database query time.
- Overall application response time.

## 15. Deployment Options

MCP applications can be deployed in different environments.

### 1. Local Development

Run MCP servers locally using STDIO.

Useful for:

- Learning.
- Development.
- Debugging.
- Local integrations.

### 2. Remote Deployment

Deploy an MCP server using Streamable HTTP.

Useful for:

- Remote clients.
- Shared services.
- Hosted applications.
- Distributed systems.

### 3. Containerized Deployment

Use Docker to package the application and its dependencies.

Example Docker command:

```bash
docker build -t ai-customer-support .
```

Run the container:

```bash
docker run -p 8000:8000 ai-customer-support
```

The actual container configuration must match the server's transport and network setup.

### 4. Cloud Deployment

MCP applications can run on cloud infrastructure.

Common deployment platforms include:

- AWS.
- Microsoft Azure.
- Google Cloud.
- Other container-hosting platforms.

When deploying remotely, configure HTTPS, authentication, authorization, secrets, and network access appropriately.

## 16. Common Challenges in Real-World MCP Applications

| Challenge | Solution |
|---|---|
| Too many MCP tools | Organize tools by responsibility |
| Incorrect tool selection | Improve descriptions and evaluate tool selection |
| Slow API responses | Use timeouts, caching, and suitable asynchronous operations |
| Database failures | Use connection management and error handling |
| Unauthorized access | Implement authentication and authorization |
| Sensitive information exposure | Apply data filtering and access controls |
| Tool execution failures | Add validation and predictable error handling |
| Large responses | Use pagination and response limits |
| External API changes | Monitor API versions and update integrations |
| Difficult debugging | Use structured logging and MCP Inspector |

## 17. Best Practices

1. Start with a clearly defined problem.
2. Build only the tools required by the application.
3. Keep MCP servers modular.
4. Separate business logic from protocol handling.
5. Use clear tool names and descriptions.
6. Validate tool inputs.
7. Apply least-privilege permissions.
8. Protect API credentials.
9. Use parameterized database queries.
10. Handle network failures and timeouts.
11. Require confirmation for sensitive operations.
12. Use MCP Inspector during development.
13. Write automated tests.
14. Monitor production applications.
15. Document server capabilities and configuration.
16. Keep dependencies updated.
17. Treat external content and tool outputs as untrusted data.
18. Evaluate the complete AI workflow, not just individual tools.

## 18. Suggested Hands-On Projects

The following projects can help you apply MCP concepts.

### Beginner Projects

**Project 1: MCP Calculator**

Tools:

```text
add_numbers
subtract_numbers
multiply_numbers
divide_numbers
```

Concepts:

- MCP server.
- Tool registration.
- Input validation.
- MCP Inspector.

**Project 2: MCP Weather Assistant**

Tools:

```text
get_current_weather
get_weather_forecast
```

Concepts:

- External API integration.
- HTTPX.
- Asynchronous requests.
- Error handling.

**Project 3: MCP Employee Database**

Tools:

```text
get_employee_by_id
get_all_employees
get_employees_by_department
```

Concepts:

- SQLite.
- SQL.
- Database connections.
- MCP resources.

### Intermediate Projects

**Project 4: AI Customer Support Assistant**

Features:

- Search customer information.
- Retrieve order status.
- Search products.
- Create support tickets.

Concepts:

- Database integration.
- External APIs.
- LLM tool calling.
- Authentication.

**Project 5: AI Research Assistant**

Features:

- Search the web.
- Retrieve webpage content.
- Search documents.
- Summarize research.

Concepts:

- MCP.
- RAG.
- Search APIs.
- LLM integration.

**Project 6: AI Email Assistant**

Features:

- Search emails.
- Retrieve email details.
- Summarize messages.
- Draft email replies.

Concepts:

- OAuth.
- External API integration.
- Permissions.
- Human approval.

### Advanced Projects

**Project 7: Multi-Service AI Assistant**

Features:

- Connect to multiple MCP servers.
- Search databases.
- Access external APIs.
- Coordinate multiple tools.
- Maintain conversation context.

Concepts:

- Multiple MCP clients and servers.
- Agent workflows.
- LangGraph.
- Authentication.
- Observability.

**Project 8: Enterprise AI Knowledge Assistant**

Features:

- Search internal documents.
- Retrieve company information.
- Query authorized databases.
- Summarize information.
- Provide source references.

Concepts:

- MCP.
- RAG.
- Vector databases.
- Access control.
- Evaluation.
- Production deployment.

## 19. Interview Questions and Answers

### Q1. What makes an MCP application real-world ready?

A real-world MCP application includes reliable tool execution, database and API integration, security, authentication, error handling, testing, monitoring, and deployment.

### Q2. Can one MCP client connect to multiple MCP servers?

Yes. An MCP host can manage multiple MCP clients, with each client communicating with an MCP server.

### Q3. Can one MCP server connect to multiple external APIs?

Yes. An MCP server can expose multiple tools that communicate with different external services.

### Q4. What is the role of an LLM in an MCP application?

The LLM understands user requests, determines which tools may be useful, and generates responses using the results returned by the application.

### Q5. Does MCP replace LangChain or LangGraph?

No. MCP provides a standardized protocol for connecting applications with tools and context. LangChain and LangGraph provide additional frameworks for building LLM applications and agent workflows.

### Q6. How do you secure an MCP application?

Use authentication, authorization, input validation, least-privilege permissions, secure credential storage, and controlled access to sensitive operations.

### Q7. Why is human approval important?

Human approval helps prevent unintended actions when an application performs sensitive or consequential operations, such as sending emails, deleting records, or making purchases.

### Q8. How do you test a real-world MCP application?

Use unit tests, integration tests, MCP Inspector, security testing, AI evaluations, and performance testing.

### Q9. What is the difference between a prototype and a production MCP application?

A prototype demonstrates basic functionality. A production application additionally requires security, reliability, monitoring, testing, scalability, and operational controls.

### Q10. How do you improve MCP application performance?

Use asynchronous operations where appropriate, optimize database queries, cache suitable results, limit large responses, and configure timeouts.

### Q11. Can MCP applications work with private databases?

Yes. An MCP server can connect to a private database, provided it has the required network access and permissions.

### Q12. What is the role of MCP Inspector in development?

It allows developers to connect to MCP servers, discover capabilities, execute tools, inspect results, and debug server behavior.

### Q13. What are common risks in AI applications connected to external systems?

Common risks include unauthorized access, prompt injection, unsafe tool execution, data leakage, excessive permissions, and insecure external API integrations.

### Q14. How do you handle an external API failure?

Use timeouts, controlled retries, error handling, rate-limit management, and meaningful error responses. The application should avoid pretending that an unavailable service returned valid information.

### Q15. How would you design an enterprise MCP application?

I would first identify business requirements, define the tools, separate services into modular MCP servers, integrate databases and external APIs, implement authentication and authorization, test the complete workflow, and deploy with monitoring and security controls.

## 20. Summary

In this topic, we learned:

- What makes an MCP application suitable for real-world use.
- How to design MCP application architecture.
- How to build an AI weather assistant.
- How to build an AI database assistant.
- How to build an AI customer support assistant.
- How to integrate email services.
- How to build research and e-commerce assistants.
- How to create an AI developer assistant.
- How to integrate MCP with document retrieval.
- How to structure an MCP project.
- How to test and deploy applications.
- Production security considerations.
- Real-world project ideas.
- Interview questions and answers.

**Key takeaway:** MCP becomes especially useful when it connects AI applications with real systems. By combining LLMs, MCP clients, MCP servers, databases, and external APIs, developers can build applications that retrieve information and perform controlled real-world operations.

## 21. Further Reading

- [Official MCP Documentation](https://modelcontextprotocol.io/)
- [MCP Architecture](https://modelcontextprotocol.io/specification/2026-07-28/architecture)
- [Official MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector)
- [LangChain Documentation](https://docs.langchain.com/)
- [LangGraph Documentation](https://docs.langchain.com/oss/python/langgraph/overview)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)

---

## Next Topic

`31-mcp-best-practices.md`
