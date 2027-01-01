# MCP Best Practices

Building an MCP server or client is not only about making tools work. A reliable MCP application must also be secure, maintainable, efficient, testable, and easy to use.

In this topic, we will learn the best practices for designing, developing, testing, and deploying production-ready MCP applications.

---

## 1. What Are MCP Best Practices?

MCP best practices are recommended development principles that help developers build reliable and secure Model Context Protocol applications.

They help us:

- Build secure MCP servers.
- Design clear and useful tools.
- Handle errors properly.
- Protect sensitive information.
- Improve performance.
- Make applications easier to maintain.
- Test MCP components effectively.

**Example:**

Imagine building an MCP server that allows an AI assistant to access a company's database.

A poor implementation might allow the assistant to execute any SQL query.

A better implementation would:

- Expose only approved database operations.
- Validate every input.
- Use read-only access when possible.
- Hide database credentials.
- Limit the amount of returned data.
- Log important operations.

This makes the application safer and easier to manage.

---

## 2. Design Small and Focused Tools

Each MCP tool should perform a specific task.

Avoid creating one large tool that handles many unrelated operations.

### Poor design

```python
@mcp.tool()
async def manage_database(
    action: str,
    table: str,
    query: str
):
    # Handles every database operation
    pass
```

This tool has too many responsibilities and makes validation more difficult.

### Better design

```python
@mcp.tool()
async def get_user(user_id: int):
    """Retrieve a user by ID."""
    pass


@mcp.tool()
async def create_user(name: str, email: str):
    """Create a new user."""
    pass


@mcp.tool()
async def delete_user(user_id: int):
    """Delete a user by ID."""
    pass
```

Each tool has a clear purpose.

### Benefits

- Easier testing.
- Better input validation.
- Clearer tool descriptions.
- Easier debugging.
- More predictable AI tool selection.

**Best practice:** Keep tools focused and give each tool one clear responsibility.

---

## 3. Write Clear Tool Names and Descriptions

AI applications use tool names and descriptions to understand which tools are available and when to use them.

Avoid unclear names such as:

```python
@mcp.tool()
async def process(data: str):
    """Process data."""
    pass
```

Prefer descriptive names:

```python
@mcp.tool()
async def search_products(product_name: str):
    """
    Search the product catalogue using a product name.
    Returns matching products with their names and prices.
    """
    pass
```

A good tool description should explain:

1. What the tool does.
2. When it should be used.
3. What inputs it expects.
4. What information it returns.
5. Any important limitations.

**Best practice:** Use meaningful names and descriptions so both developers and AI applications can understand the tool's purpose.

---

## 4. Validate All Inputs

Never assume that inputs received from an AI application or MCP client are correct.

Validate:

- Data types.
- Required fields.
- Input length.
- Allowed values.
- Numeric ranges.
- File paths.
- URLs.
- Database identifiers.

Example:

```python
@mcp.tool()
async def calculate_discount(
    price: float,
    discount: float
):
    """Calculate a discounted product price."""

    if price < 0:
        raise ValueError("Price cannot be negative.")

    if not 0 <= discount <= 100:
        raise ValueError(
            "Discount must be between 0 and 100."
        )

    final_price = price - (price * discount / 100)

    return {
        "original_price": price,
        "discount": discount,
        "final_price": round(final_price, 2)
    }
```

Here, the tool checks the input before performing the calculation.

**Best practice:** Validate inputs at the server boundary, even if the client also performs validation.

---

## 5. Follow the Principle of Least Privilege

The principle of least privilege means giving an application only the permissions it needs to perform its task.

For example, a database MCP server that only retrieves customer information should not receive permission to delete the entire database.

### Example

| Application | Recommended permission |
|---|---|
| Customer lookup server | Read-only database access |
| Report generation server | Read-only access to required tables |
| File search server | Access to approved directories |
| Email assistant | Permission to send emails only after required approval |

Avoid:

- Giving every tool administrator access.
- Sharing unrestricted filesystem access.
- Exposing unnecessary database tables.
- Giving an MCP server access to unrelated services.

**Best practice:** Use separate credentials and permissions for different MCP servers and operations.

---

## 6. Protect API Keys and Secrets

MCP applications often connect to external APIs, databases, and cloud services.

These integrations may require:

- API keys.
- Database passwords.
- Access tokens.
- Client secrets.
- Service credentials.

Never hardcode secrets directly into source code.

### Incorrect approach

```python
API_KEY = "my-secret-api-key"
```

This can expose credentials if the code is uploaded to GitHub.

### Better approach

Use environment variables:

```python
import os

API_KEY = os.getenv("WEATHER_API_KEY")

if not API_KEY:
    raise RuntimeError(
        "WEATHER_API_KEY is not configured."
    )
```

Create a `.env` file for local development:

```env
WEATHER_API_KEY=your_api_key_here
```

Add it to `.gitignore`:

```gitignore
.env
.venv/
__pycache__/
```

For production, use an appropriate secrets manager or secure environment configuration.

**Best practice:** Never commit real credentials, tokens, or passwords to GitHub.

---

## 7. Handle Errors Properly

Errors can occur when:

- An external API is unavailable.
- A database connection fails.
- An input is invalid.
- A requested resource does not exist.
- A tool execution times out.

Do not allow unexpected failures to crash the entire application.

Example:

```python
import httpx

@mcp.tool()
async def get_weather(city: str):
    """Retrieve weather information for a city."""

    try:
        async with httpx.AsyncClient(
            timeout=10.0
        ) as client:

            response = await client.get(
                "https://api.example.com/weather",
                params={"city": city}
            )

            response.raise_for_status()

            return response.json()

    except httpx.TimeoutException:
        return {
            "error": "Weather service timed out."
        }

    except httpx.HTTPStatusError:
        return {
            "error": "Weather service returned an error."
        }

    except httpx.RequestError:
        return {
            "error": "Unable to connect to weather service."
        }
```

In a real application, also consider how errors should be represented to the client and whether the tool failure should be marked as an MCP error.

**Best practice:** Return useful error information without exposing internal stack traces, credentials, or sensitive system details.

---

## 8. Use Resources and Tools Correctly

MCP provides different primitives for different purposes.

| Primitive | Main purpose | Example |
|---|---|---|
| Tools | Perform actions | Create a support ticket |
| Resources | Provide context or data | Read a customer profile |
| Prompts | Provide reusable instructions | Generate a support response |

Do not use a tool for every operation.

For example:

- Use a resource to expose a document.
- Use a tool to search, update, or delete information.
- Use a prompt to provide a reusable workflow or instruction template.

**Best practice:** Choose the MCP primitive that matches the operation.

---

## 9. Use Pagination and Response Limits

Returning too much data can create performance problems and consume unnecessary context in AI applications.

Imagine a database contains 100,000 customer records.

Returning all records in one tool response is inefficient.

Instead, use pagination.

Example:

```python
@mcp.tool()
async def get_customers(
    page: int = 1,
    page_size: int = 20
):
    """Retrieve customers using pagination."""

    if page < 1:
        raise ValueError("Page must be at least 1.")

    if not 1 <= page_size <= 100:
        raise ValueError(
            "Page size must be between 1 and 100."
        )

    offset = (page - 1) * page_size

    # Retrieve only the requested records.
    return {
        "page": page,
        "page_size": page_size,
        "offset": offset
    }
```

This example demonstrates pagination parameters. A real implementation must use them in its database query.

Other useful techniques include:

- Limiting returned records.
- Filtering unnecessary fields.
- Summarizing large results.
- Supporting search and filtering.
- Avoiding duplicate data.

**Best practice:** Return only the information needed to complete the requested task.

---

## 10. Use Async Operations Where Appropriate

MCP applications frequently communicate with external services.

Examples include:

- Database servers.
- REST APIs.
- File systems.
- AI models.
- Cloud services.

Asynchronous operations can help applications handle multiple I/O operations efficiently.

Example:

```python
import httpx

async def fetch_data(url: str):
    async with httpx.AsyncClient() as client:
        response = await client.get(url)
        response.raise_for_status()

        return response.json()
```

Using `async` and `await` can improve responsiveness when working with I/O-bound operations.

However, asynchronous programming does not automatically make every application faster. CPU-heavy operations may need separate execution strategies.

**Best practice:** Use asynchronous libraries for I/O-bound operations and avoid blocking the event loop.

---

## 11. Use Appropriate Transport Mechanisms

MCP supports different transport mechanisms for communication between clients and servers.

Two important options are:

### STDIO

Useful for local MCP servers launched as subprocesses.

Common use cases:

- Local development tools.
- Desktop AI applications.
- Local filesystem integrations.

### Streamable HTTP

Useful for remote MCP servers accessed over HTTP.

Common use cases:

- Hosted MCP services.
- Remote integrations.
- Applications accessed by multiple clients.

Choose the transport based on deployment and security requirements.

**Best practice:** Use STDIO for suitable local integrations and Streamable HTTP for remote communication. Configure authentication and network protections appropriately for remote servers.

---

## 12. Follow MCP Security Guidelines

Security should be considered from the beginning of development.

Important security practices include:

### Input security

- Validate all inputs.
- Prevent SQL injection.
- Prevent command injection.
- Restrict filesystem paths.
- Validate external URLs.

### Authentication and authorization

- Verify the identity of authorized clients.
- Check permissions before sensitive operations.
- Use appropriate token validation.
- Do not accept tokens intended for another service.

### Tool security

- Review what each tool can access.
- Require confirmation for sensitive actions where appropriate.
- Avoid exposing dangerous operations unnecessarily.
- Treat tool descriptions and outputs as untrusted data.

### Network security

- Use HTTPS for remote communication.
- Restrict access to trusted destinations.
- Protect against Server-Side Request Forgery (SSRF).
- Configure timeouts and request limits.

**Best practice:** Never assume that an MCP client, tool description, resource, or returned result is automatically trustworthy.

---

## 13. Require Human Approval for Sensitive Actions

Some MCP tools perform operations that can have real-world consequences.

Examples:

- Sending emails.
- Deleting files.
- Updating customer records.
- Making payments.
- Publishing content.
- Changing account permissions.

For sensitive or irreversible operations, consider adding human approval.

### Example workflow

```text
User Request
     |
     v
AI Assistant
     |
     v
MCP Tool
     |
     v
Approval Required?
     |
  +--+--+
  |     |
 Yes    No
  |     |
  v     v
Human  Execute
Review Action
  |
  v
Execute After Approval
  |
  v
Return Result
```

The exact approval mechanism depends on the application. It may be implemented in the host application rather than inside the MCP server.

**Best practice:** Make sensitive actions visible to users and require appropriate authorization before execution.

---

## 14. Add Logging and Monitoring

Logging helps developers understand what happens inside an MCP application.

Useful information includes:

- Server startup and shutdown.
- Client connection events.
- Tool execution status.
- Execution duration.
- Validation failures.
- External API failures.
- Authentication failures.

Example:

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logger = logging.getLogger(__name__)

async def process_request():
    logger.info("Processing request")

    try:
        # Application logic
        logger.info("Request completed successfully")

    except Exception:
        logger.exception("Request processing failed")
        raise
```

Avoid logging:

- API keys.
- Passwords.
- Access tokens.
- Private customer information.
- Sensitive request or response content.

For production applications, use structured logs and monitoring tools where appropriate.

**Best practice:** Log useful operational information while protecting sensitive data.

---

## 15. Test MCP Servers and Clients

Testing helps verify that MCP components work correctly.

Important testing areas include:

### Unit testing

Test individual functions and business logic.

### Tool testing

Verify that tools:

- Accept valid inputs.
- Reject invalid inputs.
- Return expected results.
- Handle failures properly.

### Integration testing

Test communication between:

- MCP clients and servers.
- Servers and databases.
- Servers and external APIs.

### Security testing

Check:

- Unauthorized access.
- Invalid inputs.
- Path traversal.
- Injection vulnerabilities.
- Permission boundaries.

### Example test cases

| Test case | Expected result |
|---|---|
| Valid user ID | Return user information |
| Invalid user ID | Return a validation error |
| Missing API key | Fail safely |
| Database unavailable | Return a useful error |
| Unauthorized request | Deny access |

Tools such as MCP Inspector can help developers inspect and test MCP servers during development.

**Best practice:** Test normal scenarios, edge cases, and failure scenarios before deployment.

---

## 16. Keep MCP Servers Maintainable

A good MCP project should have a clean structure.

Example:

```text
mcp-project/
│
├── server.py
├── config.py
├── requirements.txt
├── .env.example
├── .gitignore
│
├── tools/
│   ├── user_tools.py
│   └── search_tools.py
│
├── resources/
│   └── user_resources.py
│
├── services/
│   ├── database.py
│   └── api_client.py
│
├── tests/
│   ├── test_tools.py
│   └── test_services.py
│
└── README.md
```

Benefits:

- Easier navigation.
- Better code organization.
- Easier testing.
- Easier collaboration.
- Simpler maintenance.

Other recommendations:

- Keep dependencies updated.
- Use version control.
- Document configuration.
- Maintain a clear README.
- Use type hints.
- Avoid unnecessary code duplication.

---

## 17. Version and Document Your MCP Server

Documentation helps other developers understand how to use your MCP server.

A useful README should include:

1. Project overview.
2. Features.
3. Requirements.
4. Installation instructions.
5. Environment variables.
6. Available tools.
7. Available resources.
8. Available prompts.
9. How to connect an MCP client.
10. Security considerations.
11. Testing instructions.

Also consider how changes affect existing clients.

For example, changing a tool's name or removing an input parameter may break an application that depends on the previous interface.

**Best practice:** Make interface changes carefully, document them, and use clear versioning for your application.

---

## 18. Optimize Performance

Performance matters when MCP servers handle multiple requests or communicate with external services.

Useful optimization techniques include:

- Reusing HTTP clients when appropriate.
- Using connection pooling.
- Adding request timeouts.
- Limiting response sizes.
- Avoiding unnecessary database queries.
- Using efficient database indexes.
- Caching suitable read-only results.
- Avoiding repeated expensive computations.

Do not introduce caching without considering data freshness, privacy, and access-control boundaries.

**Best practice:** Measure performance before optimizing and focus on actual bottlenecks.

---

## 19. Deployment Best Practices

Before deploying an MCP server, check the following:

- Configure production environment variables.
- Remove development-only credentials.
- Enable appropriate authentication.
- Use HTTPS for remote services.
- Configure request timeouts.
- Restrict network access.
- Add monitoring and logging.
- Test the production configuration.
- Document deployment and recovery procedures.

For remote MCP servers, also consider:

- Rate limiting.
- Resource limits.
- Availability monitoring.
- Secure token handling.
- Graceful shutdown.
- Dependency and security updates.

**Best practice:** Treat an MCP server like any other production service. It needs operational monitoring, security controls, and maintenance.

---

## 20. Common MCP Development Mistakes

| Mistake | Better approach |
|---|---|
| Creating tools with unclear names | Use descriptive names |
| Exposing unrestricted access | Apply least privilege |
| Hardcoding API keys | Use secure configuration |
| Accepting unvalidated inputs | Validate every input |
| Returning huge responses | Use pagination and limits |
| Ignoring errors | Handle failures properly |
| Giving every tool administrator permissions | Use restricted permissions |
| Exposing sensitive logs | Redact private information |
| Skipping tests | Test normal and failure scenarios |
| Using outdated SDK examples | Follow current SDK documentation |
| Deploying without authentication | Apply suitable security controls |
| Allowing sensitive actions without review | Add appropriate approval workflows |

---

## 21. MCP Production Readiness Checklist

Before deploying an MCP application, use this checklist.

### Server design

- [ ] Every tool has a clear purpose.
- [ ] Tool names and descriptions are meaningful.
- [ ] Resources and prompts are used appropriately.
- [ ] Inputs are validated.
- [ ] Responses are limited to necessary information.

### Security

- [ ] API keys are stored securely.
- [ ] Least privilege is implemented.
- [ ] Authentication and authorization are configured where required.
- [ ] Sensitive operations have suitable approval controls.
- [ ] External URLs and file paths are validated.
- [ ] Sensitive information is not exposed in logs.

### Reliability

- [ ] Errors are handled properly.
- [ ] Timeouts are configured.
- [ ] External service failures are handled.
- [ ] Logging and monitoring are available.
- [ ] Graceful shutdown is supported.

### Testing and deployment

- [ ] Unit tests are available.
- [ ] Integration tests are completed.
- [ ] Security tests are performed.
- [ ] Documentation is complete.
- [ ] Production configuration is reviewed.
- [ ] Dependencies are maintained.

---

## 22. Final Summary

MCP best practices help developers build secure, reliable, and production-ready applications.

The most important principles are:

1. Design small and focused tools.
2. Write clear tool names and descriptions.
3. Validate every input.
4. Follow least-privilege access.
5. Protect API keys and secrets.
6. Handle errors properly.
7. Use resources, tools, and prompts correctly.
8. Limit large responses.
9. Use asynchronous operations appropriately.
10. Apply MCP security guidelines.
11. Require approval for sensitive actions.
12. Add logging and monitoring.
13. Test clients and servers.
14. Maintain clean project structure.
15. Document and version your server.
16. Optimize based on measurements.
17. Deploy with appropriate security and monitoring.

Remember:

**A working MCP server is not automatically a production-ready MCP server. Security, reliability, testing, and maintainability are equally important.**

---

## 23. Interview Questions and Answers

### Q1. What are MCP best practices?

MCP best practices are recommended principles for building secure, reliable, efficient, and maintainable MCP clients and servers.

### Q2. Why should MCP tools have a single responsibility?

Focused tools are easier to understand, test, validate, maintain, and select correctly.

### Q3. What is the principle of least privilege?

It means giving an application or tool only the permissions required to perform its specific task.

### Q4. Why is input validation important in MCP?

Input validation prevents invalid or malicious data from reaching application logic, databases, and external services.

### Q5. How should API keys be stored?

API keys should be stored in environment variables or secure secrets managers rather than hardcoded in source code.

### Q6. How can MCP applications handle large responses?

They can use pagination, filtering, response limits, and selective data retrieval.

### Q7. Why is asynchronous programming useful in MCP?

It helps applications handle I/O-bound operations efficiently, especially when communicating with databases and external APIs.

### Q8. Why is logging important?

Logging helps developers investigate errors, monitor tool execution, understand application behavior, and diagnose production issues.

### Q9. Why should sensitive MCP operations require approval?

Operations such as deleting data, sending emails, or making payments can have significant consequences. Appropriate approval reduces the risk of unintended actions.

### Q10. What is the difference between STDIO and Streamable HTTP?

STDIO is commonly used for local subprocess-based communication, while Streamable HTTP supports communication with remote MCP servers over HTTP.

### Q11. How can you secure an MCP server?

Use input validation, authentication, authorization, least privilege, secure secret management, network restrictions, and appropriate approval controls.

### Q12. What should be tested before deploying an MCP server?

Test tool inputs and outputs, error handling, client-server communication, database integrations, authentication, authorization, and security boundaries.

### Q13. Why is documentation important for MCP servers?

Documentation explains how to install, configure, connect, test, and use the server, making it easier for other developers to maintain.

### Q14. What is the biggest mistake developers make when building MCP applications?

One major mistake is focusing only on making tools work without considering security, permissions, validation, testing, and failure handling.

### Q15. What makes an MCP application production-ready?

A production-ready MCP application has well-designed tools, proper security, reliable error handling, tests, monitoring, documentation, and a secure deployment configuration.

---

## 24. Official Resources

- [Model Context Protocol Documentation](https://modelcontextprotocol.io/docs/getting-started/intro)
- [MCP Specification](https://modelcontextprotocol.io/specification/2025-11-25)
- [MCP Security Best Practices](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector)

---

## Next Topic

This completes the planned **MCP – From Basics to Advanced** learning roadmap.

You have covered MCP fundamentals, architecture, primitives, transports, lifecycle, protocol messages, Python development, AI integrations, security, testing, databases, external APIs, real-world applications, and best practices.

**Recommended next step:** Build a complete real-world MCP project that combines a Python MCP server, database integration, external API tools, and an AI client.
