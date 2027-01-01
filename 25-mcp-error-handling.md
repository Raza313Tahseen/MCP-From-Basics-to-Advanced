# MCP Error Handling

## 1. Introduction

Error handling is an important part of building reliable Model Context Protocol (MCP) applications.

An MCP application may communicate with multiple systems, including:

- MCP clients.
- MCP servers.
- Large Language Models (LLMs).
- Databases.
- External APIs.
- File systems.
- Authentication services.

During these interactions, different types of errors can occur.

For example:

- A requested tool does not exist.
- A tool receives invalid input.
- A database connection fails.
- An API request times out.
- An access token expires.
- A server becomes unavailable.
- An operation fails while processing data.

Without proper error handling, these problems can crash applications or produce confusing results.

**MCP error handling helps applications identify failures, communicate useful information, and recover safely.**

## 2. What Is Error Handling?

Error handling is the process of detecting, managing, and responding to errors that occur during application execution.

For example, consider an MCP tool that adds two numbers.

```python
def add_numbers(a, b):
    return a + b
```

If the application receives invalid input, the operation may fail.

A better implementation validates the input and handles the error.

```python
def add_numbers(a, b):
    if not isinstance(a, (int, float)):
        raise ValueError("First value must be a number")

    if not isinstance(b, (int, float)):
        raise ValueError("Second value must be a number")

    return a + b
```

Now the application can identify invalid input instead of silently producing an incorrect result.

## 3. Why Is Error Handling Important in MCP?

MCP applications involve communication between different components.

A failure in one component can affect the entire workflow.

For example:

```text
User
 |
 v
AI Application
 |
 v
MCP Client
 |
 v
MCP Server
 |
 +------> Database
 |
 +------> External API
 |
 v
Tool Result
```

Suppose the MCP server calls an external API, but the API is unavailable.

Without error handling, the tool may fail unexpectedly.

With proper error handling, the MCP server can return a meaningful error and allow the application to decide what to do next.

### Main Benefits

1. Prevents unexpected application crashes.
2. Makes debugging easier.
3. Improves application reliability.
4. Helps identify the source of failures.
5. Provides meaningful error messages.
6. Supports safe retry mechanisms.
7. Prevents sensitive information from leaking.
8. Improves the experience of users and AI agents.

## 4. Types of Errors in MCP

MCP applications can experience several categories of errors.

### 1. Connection Errors

These errors occur when the client cannot establish or maintain communication with the MCP server.

Examples:

- Server is unavailable.
- Connection is refused.
- Network connection is interrupted.
- Server process unexpectedly stops.

### 2. Authentication Errors

These occur when the request does not contain valid authentication credentials.

Examples:

- Missing access token.
- Invalid access token.
- Expired access token.
- Invalid token signature.

### 3. Authorization Errors

These occur when an authenticated user does not have permission to perform an operation.

Example:

```text
User requests:
delete_customer

Required permission:
customer:delete

User permission:
customer:read

Result:
Access denied
```

### 4. Validation Errors

These occur when the input does not satisfy the expected format or requirements.

Example:

```json
{
  "a": "hello",
  "b": 20
}
```

If a tool expects two numbers, this input is invalid.

### 5. Tool Execution Errors

These occur while an MCP tool is executing.

Examples:

- Division by zero.
- File not found.
- Database query failure.
- Invalid business operation.
- Unexpected application exception.

### 6. External API Errors

These occur when an MCP server communicates with an external service.

Examples:

- API returns HTTP 500.
- API request times out.
- API rate limit is exceeded.
- External service returns invalid data.

### 7. Resource Errors

These occur when an MCP client or server tries to access an unavailable resource.

Examples:

- Resource does not exist.
- File cannot be accessed.
- Resource content cannot be loaded.

### 8. Protocol Errors

These occur when a request or response does not follow the expected MCP protocol structure.

Examples:

- Invalid JSON-RPC message.
- Missing required fields.
- Invalid request parameters.
- Unsupported protocol operation.

## 5. Understanding MCP Error Responses

MCP uses JSON-RPC 2.0 as its message format.

JSON-RPC defines a standard structure for reporting errors.

A JSON-RPC error response contains:

- `jsonrpc`
- `id`
- `error`

Example:

```json
{
  "jsonrpc": "2.0",
  "id": 10,
  "error": {
    "code": -32602,
    "message": "Invalid parameters"
  }
}
```

### Important Error Fields

| Field | Description |
|---|---|
| `jsonrpc` | JSON-RPC protocol version |
| `id` | Identifier matching the original request |
| `error.code` | Numeric error code |
| `error.message` | Description of the error |
| `error.data` | Optional additional error information |

The `data` field can contain additional information useful to the client.

### Common JSON-RPC Error Codes

| Code | Meaning |
|---|---|
| -32700 | Parse error |
| -32600 | Invalid request |
| -32601 | Method not found |
| -32602 | Invalid params |
| -32603 | Internal error |
| -32000 to -32099 | Server-defined error range |

These are JSON-RPC error codes. An MCP implementation may also define additional application-specific errors.

## 6. Difference Between JSON-RPC Errors and Tool Execution Errors

This is an important concept in MCP.

Not every tool failure is a JSON-RPC protocol error.

MCP distinguishes between:

1. Errors that prevent an MCP request from being handled correctly.
2. Errors that occur while executing a tool.

### JSON-RPC Error

A JSON-RPC error indicates that the request itself could not be processed successfully.

Example:

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "error": {
    "code": -32601,
    "message": "Method not found"
  }
}
```

### Tool Execution Error

A tool may execute successfully at the protocol level but encounter a problem while performing its operation.

MCP tool results support an `isError` field.

Example:

```json
{
  "jsonrpc": "2.0",
  "id": 6,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "The requested file could not be found."
      }
    ],
    "isError": true
  }
}
```

Here, the MCP request was handled and a tool result was returned, but the tool operation failed.

### Comparison

| JSON-RPC Error | Tool Execution Error |
|---|---|
| Request or protocol-level failure | Failure inside tool execution |
| Returned using the JSON-RPC `error` object | Returned as a tool result |
| Does not contain a normal result | Contains a normal tool result structure |
| Example: Invalid method | Example: File not found |

**Important:** Use the correct error mechanism. Do not represent every business or tool failure as a JSON-RPC protocol error.

## 7. Common MCP Error Scenarios

### Scenario 1: Tool Not Found

An MCP client requests a tool that the server does not provide.

```text
Requested Tool:
delete_customer

Available Tools:
get_customer
update_customer

Result:
Tool not found
```

The client should handle this failure instead of assuming that every requested tool exists.

### Scenario 2: Invalid Tool Input

A tool expects an integer but receives a string.

```json
{
  "age": "twenty"
}
```

Expected:

```json
{
  "age": 20
}
```

The server should validate the input and return a clear tool error.

### Scenario 3: Database Connection Failure

An MCP tool attempts to retrieve customer information, but the database is unavailable.

```text
MCP Tool
   |
   v
Database Connection
   |
   v
Connection Failed
```

The tool should return a controlled error without exposing database credentials or internal connection details.

### Scenario 4: External API Timeout

An MCP tool calls an external API, but the API does not respond within the configured timeout.

The server should stop waiting after the timeout and return a meaningful error.

### Scenario 5: Permission Denied

A user requests an operation without the required permission.

The server should reject the operation and avoid performing any restricted action.

## 8. Error Handling in Python

Python provides several mechanisms for handling errors.

The most commonly used mechanism is `try-except`.

### Basic Example

```python
try:
    result = 10 / 0

except ZeroDivisionError:
    print("Cannot divide by zero")
```

Output:

```text
Cannot divide by zero
```

The program handles the exception instead of terminating unexpectedly.

### Using Multiple Exceptions

```python
try:
    number = int(input("Enter a number: "))
    result = 100 / number

except ValueError:
    print("Please enter a valid number")

except ZeroDivisionError:
    print("Number cannot be zero")

except Exception as error:
    print("An unexpected error occurred")
```

Different exceptions can be handled separately.

### Using Finally

The `finally` block executes whether an exception occurs or not.

```python
try:
    file = open("data.txt", "r")
    content = file.read()

except FileNotFoundError:
    print("File not found")

finally:
    print("Operation completed")
```

For files, context managers are generally preferred because they automatically close the file.

```python
try:
    with open("data.txt", "r") as file:
        content = file.read()

except FileNotFoundError:
    print("File not found")
```

## 9. Handling Errors in an MCP Tool

Let's create a simple MCP tool that divides two numbers.

The tool should handle:

- Invalid input.
- Division by zero.
- Unexpected execution errors.

Example using the MCP Python SDK's high-level server API:

```python
from mcp.server import MCPServer

server = MCPServer("Calculator Server")


@server.tool()
def divide_numbers(a: float, b: float) -> str:
    """Divide two numbers."""

    try:
        if b == 0:
            return "Error: Cannot divide by zero."

        result = a / b

        return str(result)

    except Exception:
        return "Error: Unable to complete the calculation."


if __name__ == "__main__":
    server.run()
```

This example returns an error message as tool content.

For an MCP tool that needs to explicitly mark a failure using `isError`, return an appropriate `CallToolResult`.

Example:

```python
from mcp.server import MCPServer
from mcp.types import CallToolResult, TextContent

server = MCPServer("Calculator Server")


@server.tool()
def divide_numbers(a: float, b: float) -> CallToolResult:
    """Divide two numbers."""

    if b == 0:
        return CallToolResult(
            content=[
                TextContent(
                    type="text",
                    text="Cannot divide by zero."
                )
            ],
            isError=True
        )

    result = a / b

    return CallToolResult(
        content=[
            TextContent(
                type="text",
                text=str(result)
            )
        ],
        isError=False
    )


if __name__ == "__main__":
    server.run()
```

The first example returns an ordinary text result containing an error message. The second explicitly marks the tool result as an error.

Use the second approach when the client needs to distinguish a failed tool operation from a successful result.

**Note:** These are illustrative Python SDK v2 examples. Verify the installed SDK version and its current type definitions when implementing a complete project.

## 10. Input Validation and Error Handling

Input validation is one of the most important parts of error handling.

An MCP tool should not blindly trust the arguments provided by a client or AI model.

Consider a tool that creates a user account.

It expects:

```json
{
  "name": "Alex",
  "age": 25,
  "email": "alex@example.com"
}
```

The server should validate:

- Name is not empty.
- Age is within an acceptable range.
- Email has a valid format.
- Required fields are present.

### Example

```python
def create_user(name: str, age: int, email: str):

    if not name.strip():
        raise ValueError("Name cannot be empty")

    if not 18 <= age <= 100:
        raise ValueError("Age must be between 18 and 100")

    if "@" not in email:
        raise ValueError("Invalid email address")

    return {
        "name": name,
        "age": age,
        "email": email
    }
```

For production applications, use a proper email validation library or schema validator rather than relying only on the presence of `@`.

Input validation helps prevent invalid operations and reduces unexpected failures.

## 11. Error Handling with External APIs

MCP servers often connect to external APIs.

For example, an MCP tool may retrieve weather information, search the internet, or access customer data.

External APIs can fail for several reasons.

### Example Using Python Requests

```python
import requests


def get_user(user_id):

    try:
        response = requests.get(
            f"https://api.example.com/users/{user_id}",
            timeout=10
        )

        response.raise_for_status()

        return response.json()

    except requests.exceptions.Timeout:
        return {"error": "API request timed out"}

    except requests.exceptions.HTTPError:
        return {"error": "External API returned an error"}

    except requests.exceptions.RequestException:
        return {"error": "Unable to connect to external API"}
```

### Important Practices

1. Always configure request timeouts.
2. Handle unsuccessful HTTP responses.
3. Validate API response data.
4. Avoid exposing API keys.
5. Handle rate limits.
6. Retry only when appropriate.
7. Avoid unlimited retries.

## 12. Error Handling with Databases

Database operations can fail because of:

- Connection problems.
- Invalid SQL queries.
- Missing records.
- Transaction failures.
- Constraint violations.

Example:

```python
import sqlite3


def get_customer(customer_id):

    try:
        connection = sqlite3.connect("customers.db")

        cursor = connection.cursor()

        cursor.execute(
            "SELECT * FROM customers WHERE id = ?",
            (customer_id,)
        )

        result = cursor.fetchone()

        if result is None:
            return {
                "error": "Customer not found"
            }

        return result

    except sqlite3.Error:
        return {
            "error": "Database operation failed"
        }

    finally:
        if "connection" in locals():
            connection.close()
```

The SQL query uses a parameterized value instead of directly inserting user input into the query.

For production code, use a context manager or a connection pool to manage database connections and transactions safely.

## 13. Logging Errors in MCP

Logging helps developers understand what happened when an application fails.

Instead of relying only on printed messages, applications should use structured logging.

Python provides the built-in `logging` module.

### Example

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logger = logging.getLogger(__name__)


def divide_numbers(a, b):

    try:
        return a / b

    except ZeroDivisionError:
        logger.warning(
            "Division attempted with zero denominator"
        )

        raise
```

### Common Logging Levels

| Level | Purpose |
|---|---|
| DEBUG | Detailed debugging information |
| INFO | Normal application events |
| WARNING | Unexpected but recoverable situations |
| ERROR | Operation failed |
| CRITICAL | Serious application failure |

### What Should Be Logged?

- Tool execution failures.
- Connection failures.
- Database errors.
- API failures.
- Unexpected exceptions.
- Request identifiers.
- Relevant operation names.
- Retry attempts.

### What Should Not Be Logged?

- Access tokens.
- Refresh tokens.
- Passwords.
- API keys.
- Sensitive personal information.
- Private database records.

Logs should help developers investigate errors without exposing confidential information.

## 14. Retry Mechanism in MCP

Sometimes errors are temporary.

For example:

- Network connection is interrupted.
- An external API is temporarily unavailable.
- A database service experiences a short interruption.

In these situations, retrying an operation may help.

A retry mechanism attempts an operation again after a failure.

### Example

```python
import time


def call_external_service():

    for attempt in range(3):

        try:
            print("Calling external service")

            # Simulated operation
            result = "Success"

            return result

        except ConnectionError:

            if attempt == 2:
                raise

            time.sleep(2)
```

This example makes up to three attempts.

### Exponential Backoff

Instead of waiting the same amount of time after every failure, exponential backoff increases the waiting time.

Example:

```text
Attempt 1: Immediate request
Attempt 2: Wait 1 second
Attempt 3: Wait 2 seconds
Attempt 4: Wait 4 seconds
Attempt 5: Wait 8 seconds
```

This reduces unnecessary pressure on an unavailable service.

### Important Retry Rules

- Retry only temporary and recoverable failures.
- Use a maximum retry count.
- Add timeouts.
- Respect API rate limits and `Retry-After` headers.
- Use jitter to avoid synchronized retry spikes.
- Do not retry invalid input or permission failures.
- Be careful when retrying operations that modify data.

For operations such as payments or deleting records, use idempotency mechanisms where supported to avoid duplicate actions.

## 15. Timeout Handling

A timeout defines how long an application waits for an operation to complete.

Without timeouts, an MCP tool may wait indefinitely for a slow external service.

Example:

```python
import requests


def fetch_data():

    try:
        response = requests.get(
            "https://api.example.com/data",
            timeout=5
        )

        response.raise_for_status()

        return response.json()

    except requests.Timeout:
        return {
            "error": "Request exceeded the time limit"
        }
```

Here, the request uses a five-second timeout.

Timeouts should be configured according to the operation and service requirements.

In asynchronous applications, use the corresponding asynchronous timeout mechanism.

## 16. Handling Errors in an MCP Client

MCP clients also need error handling.

For example, an MCP client may fail when connecting to a server or calling a tool.

A client should handle:

- Connection failures.
- Server disconnections.
- Tool execution errors.
- Protocol errors.
- Unexpected response formats.

Illustrative Python SDK v2 example:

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

    try:
        async with Client(server_params) as client:

            result = await client.call_tool(
                "divide_numbers",
                {"a": 10, "b": 0}
            )

            if result.isError:
                print("Tool execution failed")

                for item in result.content:
                    if hasattr(item, "text"):
                        print(item.text)

            else:
                print("Tool result:", result.content)

    except Exception:
        print("Unable to communicate with the MCP server")


if __name__ == "__main__":
    asyncio.run(main())
```

The client checks the `isError` field to distinguish a tool execution failure from a successful result.

The broad exception handler is suitable only as a simplified example. Production applications should catch specific connection, transport, and protocol exceptions provided by their installed SDK version.

## 17. Error Handling in AI Agent Workflows

MCP is frequently used with AI agents.

An AI agent may call an MCP tool as part of a larger workflow.

Consider an agent that retrieves customer information and updates a record.

```text
User Request
     |
     v
AI Agent
     |
     v
MCP Client
     |
     v
MCP Server
     |
     v
Update Customer Tool
     |
     v
Database
```

Suppose the database is unavailable.

The tool returns an error.

The agent can then:

1. Identify that the operation failed.
2. Understand the returned error.
3. Decide whether a retry is appropriate.
4. Try another permitted approach if available.
5. Inform the user if the operation cannot be completed.

### Example

```text
User:
Update my customer address.

AI Agent:
Calls update_customer tool.

MCP Server:
Database connection failed.

Tool Result:
isError = true

AI Agent:
The update could not be completed because
the customer database is temporarily unavailable.
```

The agent should never claim that the address was updated when the tool reports a failure.

### Important Considerations

- Do not allow unlimited retries.
- Do not retry unsafe operations automatically.
- Do not ignore authorization failures.
- Do not expose internal stack traces to users.
- Verify the operation result before reporting success.

## 18. Error Recovery Strategies

Error recovery means taking appropriate steps after a failure.

Different errors require different recovery strategies.

| Error | Possible Recovery |
|---|---|
| Temporary network failure | Retry with backoff |
| Invalid input | Ask for corrected input |
| Expired token | Obtain a new token through the proper authorization flow |
| Permission denied | Request appropriate authorization |
| Tool not found | Refresh tool information or report unavailable tool |
| Database unavailable | Retry within limits or report service unavailability |
| API rate limit | Respect the retry-after period |
| Missing resource | Ask for a valid resource identifier |

Not every error should be retried.

Some failures require user action or a change in permissions.

## 19. Error Handling Best Practices

Follow these practices when developing MCP applications:

1. Validate input before executing tools.
2. Use the correct JSON-RPC error structure for protocol-level failures.
3. Use `isError` for tool execution failures.
4. Catch expected exceptions explicitly.
5. Avoid unnecessary broad exception handling.
6. Configure timeouts for external operations.
7. Implement limited retries for temporary failures.
8. Use exponential backoff and jitter when appropriate.
9. Log errors without exposing sensitive information.
10. Return clear and meaningful error messages.
11. Avoid returning internal stack traces to clients.
12. Handle connection failures gracefully.
13. Check authorization before performing protected operations.
14. Use idempotency protections for retryable state-changing operations.
15. Monitor recurring failures.
16. Test both successful and unsuccessful execution paths.
17. Never report success when the requested operation has failed.

## 20. Practical Example: Building a Reliable Customer MCP Tool

Let's consider a customer support MCP server.

It exposes a tool named:

```text
get_customer_details
```

The tool retrieves customer information from a database.

Possible failures include:

- Invalid customer ID.
- Customer not found.
- Database unavailable.
- Unexpected application error.

### Example Implementation

```python
import sqlite3
import logging

from mcp.server import MCPServer
from mcp.types import CallToolResult, TextContent


logging.basicConfig(level=logging.INFO)

logger = logging.getLogger(__name__)

server = MCPServer("Customer Support Server")


@server.tool()
def get_customer_details(
    customer_id: int
) -> CallToolResult:

    try:

        if customer_id <= 0:
            return CallToolResult(
                content=[
                    TextContent(
                        type="text",
                        text="Customer ID must be positive."
                    )
                ],
                isError=True
            )

        with sqlite3.connect("customers.db") as connection:

            cursor = connection.cursor()

            cursor.execute(
                "SELECT name, email FROM customers WHERE id = ?",
                (customer_id,)
            )

            customer = cursor.fetchone()

        if customer is None:

            return CallToolResult(
                content=[
                    TextContent(
                        type="text",
                        text="Customer not found."
                    )
                ],
                isError=True
            )

        name, email = customer

        return CallToolResult(
            content=[
                TextContent(
                    type="text",
                    text=f"Name: {name}, Email: {email}"
                )
            ],
            isError=False
        )

    except sqlite3.Error:

        logger.exception(
            "Database failure while retrieving customer"
        )

        return CallToolResult(
            content=[
                TextContent(
                    type="text",
                    text="Customer information is temporarily unavailable."
                )
            ],
            isError=True
        )

    except Exception:

        logger.exception(
            "Unexpected error in get_customer_details"
        )

        return CallToolResult(
            content=[
                TextContent(
                    type="text",
                    text="Unable to retrieve customer information."
                )
            ],
            isError=True
        )


if __name__ == "__main__":
    server.run()
```

### What Does This Example Demonstrate?

1. Input validation prevents invalid customer IDs.
2. Parameterized SQL protects against SQL injection.
3. Database errors are handled.
4. Unexpected errors are logged.
5. Sensitive internal details are not returned to the user.
6. The tool explicitly marks failed operations using `isError`.

**Production note:** This example demonstrates tool-level error handling. Authentication, authorization, resource ownership checks, and other access-control policies must also be implemented where required.

## 21. Testing MCP Error Handling

Testing helps verify that an MCP application behaves correctly when something goes wrong.

You should test both successful and failed operations.

### Test Cases

| Test Case | Expected Result |
|---|---|
| Valid tool input | Successful result |
| Invalid input | Validation error |
| Missing tool | Method or tool-not-found error |
| Missing resource | Resource-related error |
| Database unavailable | Controlled tool error |
| Expired token | Authorization failure |
| Insufficient permission | Access denied |
| External API timeout | Timeout error |
| Unexpected exception | Controlled internal error |

### Example Using Pytest

```python
import pytest


def divide_numbers(a, b):

    if b == 0:
        raise ValueError("Cannot divide by zero")

    return a / b


def test_divide_numbers():

    assert divide_numbers(10, 2) == 5


def test_divide_by_zero():

    with pytest.raises(ValueError):
        divide_numbers(10, 0)
```

Run the tests:

```bash
pytest
```

Expected result:

```text
2 passed
```

Testing individual functions is useful, but complete MCP applications should also include integration tests for client-server communication and tool error responses.

## 22. Difference Between Error Handling and Error Recovery

These concepts are related but different.

| Error Handling | Error Recovery |
|---|---|
| Detects and manages errors | Attempts to restore normal operation |
| Focuses on responding to failure | Focuses on continuing after failure |
| Example: Return a timeout error | Example: Retry after a temporary timeout |
| May end the operation safely | May allow the operation to continue |

Error handling identifies and manages a failure. Error recovery attempts to continue safely when possible.

## 23. Interview Questions and Answers

### Q1. What is error handling?

Error handling is the process of detecting, managing, and responding to errors that occur during application execution.

### Q2. Why is error handling important in MCP?

MCP applications communicate with servers, databases, and external APIs. Error handling helps manage failures without crashing the application.

### Q3. What is JSON-RPC?

JSON-RPC is a remote procedure call protocol that uses JSON messages to exchange requests, responses, and notifications.

### Q4. What is the difference between a JSON-RPC error and a tool execution error?

A JSON-RPC error indicates that a request could not be processed correctly. A tool execution error is returned as a tool result with `isError` set to `true`.

### Q5. What does error code -32601 mean?

It means Method not found.

### Q6. What does error code -32602 mean?

It means Invalid params.

### Q7. What does error code -32603 mean?

It means Internal error.

### Q8. What is the purpose of `try-except` in Python?

It allows a program to catch exceptions and handle them without terminating unexpectedly.

### Q9. What is a timeout?

A timeout defines the maximum time an application waits for an operation to complete.

### Q10. What is a retry mechanism?

A retry mechanism attempts an operation again after a failure, usually when the failure may be temporary.

### Q11. What is exponential backoff?

Exponential backoff increases the waiting time between retry attempts to reduce pressure on an unavailable service.

### Q12. Should every error be retried?

No. Temporary network failures may be retryable, but invalid input and permission errors generally require a different response.

### Q13. Why is logging important?

Logging helps developers identify failures, understand application behavior, and troubleshoot problems.

### Q14. What is the difference between logging and printing?

Printing displays information, while logging provides structured messages with severity levels and can send records to different destinations.

### Q15. How should an MCP server handle database failures?

It should catch database exceptions, log useful diagnostic information, avoid exposing internal details, and return a controlled tool error.

### Q16. How should an MCP server handle an external API timeout?

It should enforce a timeout, return a meaningful error, and retry only when appropriate.

### Q17. What is the `isError` field in an MCP tool result?

It is a Boolean field that indicates whether the tool execution resulted in an error.

### Q18. Why should an MCP tool validate input?

Input validation prevents invalid or unexpected values from causing incorrect operations or security problems.

### Q19. How should an AI agent respond when an MCP tool fails?

It should interpret the error, decide whether a safe recovery is possible, and clearly inform the user if the operation cannot be completed.

### Q20. What is the difference between error handling and error recovery?

Error handling manages a failure, while error recovery attempts to restore normal operation after the failure.

## 24. Summary

Error handling is essential for developing reliable MCP applications.

Key takeaways:

- MCP applications can experience connection, authentication, authorization, validation, and execution errors.
- MCP uses JSON-RPC error responses for protocol-level failures.
- Tool execution failures can be returned using `isError`.
- Python provides `try-except` for managing exceptions.
- Input validation helps prevent invalid operations.
- Timeouts prevent applications from waiting indefinitely.
- Retry mechanisms help recover from temporary failures.
- Logging helps developers investigate problems.
- AI agents must correctly interpret tool failures.
- Testing verifies that errors are handled safely.

A well-designed MCP application should not only work when everything goes right. It should also behave safely and predictably when something goes wrong.

## 25. Further Reading

- [MCP Specification – Base Protocol](https://modelcontextprotocol.io/specification/2026-07-28/basic)
- [MCP Specification – Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification)
- [Python Exception Handling](https://docs.python.org/3/tutorial/errors.html)
- [Python Logging](https://docs.python.org/3/library/logging.html)
- [Pytest Documentation](https://docs.pytest.org/)

---

## Next Topic

`26-mcp-testing-and-debugging.md`
