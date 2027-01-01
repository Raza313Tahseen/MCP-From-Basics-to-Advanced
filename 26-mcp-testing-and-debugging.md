# MCP Testing and Debugging

## 1. Introduction

Testing and debugging are important parts of building reliable Model Context Protocol (MCP) applications.

When developing an MCP server or client, writing code is only one part of the process. We also need to verify that the application works correctly, handles errors, and communicates properly with other systems.

For example, an MCP server may expose a tool that retrieves customer information from a database.

Even if the tool is implemented correctly, problems may occur because of:

- Incorrect input parameters.
- Database connection failures.
- Unexpected tool responses.
- Communication problems between the client and server.
- Invalid protocol messages.
- Missing permissions.
- Incorrect server configuration.

Testing helps identify these problems, while debugging helps developers understand and fix them.

**Testing checks whether an application behaves as expected. Debugging identifies the cause of problems and helps resolve them.**

## 2. What Is Testing?

Testing is the process of checking whether an application or component works according to its requirements.

In MCP, testing helps verify:

- MCP server startup.
- Client-server communication.
- Tool execution.
- Resource access.
- Prompt retrieval.
- Input validation.
- Error handling.
- Database integration.
- External API integration.
- Authentication and authorization.

### Example

Suppose an MCP server provides an addition tool.

```python
def add_numbers(a, b):
    return a + b
```

We can test it using different inputs.

```python
assert add_numbers(10, 20) == 30
assert add_numbers(5, 5) == 10
assert add_numbers(-5, 5) == 0
```

These tests verify that the function produces the expected results.

## 3. What Is Debugging?

Debugging is the process of identifying, investigating, and fixing problems in an application.

Suppose an MCP tool should return:

```text
30
```

But it returns:

```text
1020
```

The problem may be caused by string concatenation instead of numerical addition.

Incorrect implementation:

```python
def add_numbers(a, b):
    return str(a) + str(b)
```

Correct implementation:

```python
def add_numbers(a, b):
    return a + b
```

Debugging helps identify the cause and correct the implementation.

## 4. Why Are Testing and Debugging Important in MCP?

MCP applications involve communication between multiple components.

A problem in one component can affect the entire workflow.

Consider this architecture:

```text
             User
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
        +------+------+
        |             |
        v             v
      Tools        Resources
        |             |
        v             v
     Database     External API
```

Testing and debugging help ensure that these components work correctly.

### Main Benefits

1. Detect bugs before deployment.
2. Verify tool execution.
3. Identify communication problems.
4. Improve application reliability.
5. Prevent unexpected failures.
6. Validate input and output formats.
7. Verify security controls.
8. Reduce debugging time.
9. Improve the user experience.
10. Make future code changes safer.

## 5. Types of Testing in MCP

Different testing methods are useful for different parts of an MCP application.

### 1. Unit Testing

Unit testing checks individual functions or components separately.

For example, testing an addition function without starting the MCP server.

```python
def add_numbers(a, b):
    return a + b


def test_add_numbers():
    assert add_numbers(10, 20) == 30
```

This test checks whether the function returns the correct result.

### 2. Integration Testing

Integration testing checks whether multiple components work correctly together.

For example:

- MCP client communicates with MCP server.
- MCP tool connects to a database.
- MCP server retrieves information from an external API.

Example:

```text
MCP Client
    |
    v
MCP Server
    |
    v
Database
    |
    v
Customer Information
```

The purpose is to verify that the complete interaction works correctly.

### 3. End-to-End Testing

End-to-end testing checks the complete application workflow.

For example:

1. User sends a request.
2. AI application identifies the required operation.
3. MCP client calls an MCP tool.
4. MCP server executes the tool.
5. Database returns information.
6. The application presents the result.

This verifies the complete workflow from the user's request to the final response.

### 4. Functional Testing

Functional testing checks whether the application performs the required operations.

Examples:

- Can the server list available tools?
- Can a client call a tool?
- Can a client read a resource?
- Can a client retrieve a prompt?

### 5. Performance Testing

Performance testing checks how the application behaves under different workloads.

Examples:

- How long does a tool call take?
- How many requests can the server handle?
- Does response time increase under heavy load?
- Does memory usage increase unexpectedly?

### 6. Security Testing

Security testing checks whether the application protects its data and operations.

Examples:

- Can an unauthorized user access a protected tool?
- Are invalid tokens rejected?
- Can malicious input affect database queries?
- Are sensitive credentials exposed in logs?
- Can one user access another user's private data?

## 6. Unit Testing MCP Tools with Pytest

Pytest is a popular Python testing framework.

It helps developers write and execute automated tests.

### Step 1: Install Pytest

```bash
pip install pytest
```

If you are using a project managed by `uv`:

```bash
uv add --dev pytest
```

### Step 2: Create a Python File

Create:

```text
calculator.py
```

Add:

```python
def add_numbers(a, b):
    return a + b


def multiply_numbers(a, b):
    return a * b


def divide_numbers(a, b):

    if b == 0:
        raise ValueError("Cannot divide by zero")

    return a / b
```

### Step 3: Create a Test File

Create:

```text
test_calculator.py
```

Add:

```python
import pytest

from calculator import (
    add_numbers,
    multiply_numbers,
    divide_numbers
)


def test_add_numbers():
    assert add_numbers(10, 20) == 30


def test_multiply_numbers():
    assert multiply_numbers(5, 4) == 20


def test_divide_numbers():
    assert divide_numbers(10, 2) == 5


def test_divide_by_zero():
    with pytest.raises(ValueError):
        divide_numbers(10, 0)
```

### Step 4: Run Tests

```bash
pytest
```

Expected output:

```text
4 passed
```

The tests verify that all three operations work and that division by zero raises the expected exception.

## 7. Testing MCP Server Tools

Unit testing individual Python functions is useful, but MCP applications also need tests for the actual protocol interaction.

For example, we should verify that:

- The server exposes the expected tools.
- Tool names are correct.
- Input schemas are correct.
- Tool calls return expected results.
- Tool failures are represented correctly.

The MCP Python SDK v2 provides a high-level `Client` API that can communicate with an MCP server.

### Example Server

Create:

```text
server.py
```

```python
from mcp.server import MCPServer

server = MCPServer("Calculator Server")


@server.tool()
def add_numbers(a: int, b: int) -> int:
    """Add two numbers."""

    return a + b


@server.tool()
def multiply_numbers(a: int, b: int) -> int:
    """Multiply two numbers."""

    return a * b


if __name__ == "__main__":
    server.run()
```

### Example Integration Test

Create:

```text
test_mcp_server.py
```

```python
import asyncio

from pathlib import Path

from mcp import Client, StdioServerParameters


async def test_mcp_tools():

    server_params = StdioServerParameters(
        command="uv",
        args=["run", "python", "server.py"],
        cwd=str(Path(__file__).parent)
    )

    async with Client(server_params) as client:

        tools = await client.list_tools()

        tool_names = [tool.name for tool in tools]

        assert "add_numbers" in tool_names
        assert "multiply_numbers" in tool_names

        result = await client.call_tool(
            "add_numbers",
            {"a": 10, "b": 20}
        )

        assert result.isError is False
        assert "30" in str(result.content)


def test_mcp_tools():
    asyncio.run(test_mcp_tools())
```

Run:

```bash
pytest -v
```

This example tests actual client-server communication through STDIO.

The server process is started by the client, and the client calls the registered MCP tools.

**Note:** This is an illustrative SDK v2 example. Adapt assertions to the exact content block types returned by your installed SDK version.

## 8. Testing MCP Resources

Resources allow MCP servers to expose data that clients can read.

For example, a server may expose:

```text
file:///project/README.md
```

A resource test should verify:

- The resource is registered.
- Its URI is correct.
- The client can read it.
- The returned content is valid.
- Missing resources are handled properly.

Illustrative client-side test:

```python
import asyncio

from pathlib import Path
from mcp import Client, StdioServerParameters


async def test_resource():

    params = StdioServerParameters(
        command="uv",
        args=["run", "python", "server.py"],
        cwd=str(Path(__file__).parent)
    )

    async with Client(params) as client:

        resources = await client.list_resources()

        assert len(resources) > 0

        resource = await client.read_resource(
            "file:///project/README.md"
        )

        assert resource is not None


asyncio.run(test_resource())
```

The resource URI must match a resource actually registered by the server.

In a real test suite, use a known test fixture rather than assuming that every server exposes the example URI.

## 9. Testing MCP Prompts

Prompts are reusable templates exposed by an MCP server.

Testing prompts helps verify:

- Prompt registration.
- Prompt names.
- Required arguments.
- Returned messages.
- Prompt content.

Example:

Suppose an MCP server exposes:

```text
summarize_document
```

It accepts:

```text
document_name
```

A test should check that requesting the prompt with a valid document name returns the expected message structure.

Illustrative test:

```python
import asyncio

from pathlib import Path
from mcp import Client, StdioServerParameters


async def test_prompt():

    params = StdioServerParameters(
        command="uv",
        args=["run", "python", "server.py"],
        cwd=str(Path(__file__).parent)
    )

    async with Client(params) as client:

        prompts = await client.list_prompts()

        prompt_names = [
            prompt.name for prompt in prompts
        ]

        assert "summarize_document" in prompt_names

        result = await client.get_prompt(
            "summarize_document",
            {"document_name": "report.pdf"}
        )

        assert len(result.messages) > 0


asyncio.run(test_prompt())
```

The test assumes that the server has registered a prompt with the specified name and argument.

## 10. What Is Debugging in MCP?

Debugging in MCP means investigating problems that occur during client-server communication, tool execution, or integration with other services.

Common debugging activities include:

- Checking server startup errors.
- Inspecting request and response messages.
- Reviewing tool input arguments.
- Checking tool execution results.
- Inspecting server logs.
- Testing database connections.
- Investigating network failures.
- Checking authentication and authorization.

### Example

Suppose an MCP client calls:

```text
add_numbers(10, 20)
```

But the tool returns an error.

The developer should investigate:

1. Is the server running?
2. Is the tool registered?
3. Are the argument names correct?
4. Are the argument types correct?
5. Is the tool implementation correct?
6. Is the client receiving the expected result?

This step-by-step process helps locate the actual problem.

## 11. Common MCP Debugging Problems

| Problem | Possible Cause |
|---|---|
| Server does not start | Incorrect command or missing dependency |
| Client cannot connect | Wrong transport configuration |
| Tool not found | Tool is not registered |
| Invalid parameters | Incorrect argument names or types |
| Tool returns an error | Problem inside the tool implementation |
| Resource cannot be read | Incorrect URI or missing resource |
| Prompt not found | Prompt is not registered |
| External API fails | Network issue or invalid credentials |
| Database query fails | Connection or SQL problem |
| Authorization fails | Invalid token or insufficient permission |

Understanding these common problems makes debugging easier.

## 12. Debugging with Python Logging

Logging is one of the simplest and most useful debugging techniques.

Python provides a built-in logging module.

Example:

```python
import logging

logging.basicConfig(
    level=logging.DEBUG,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logger = logging.getLogger(__name__)


def add_numbers(a, b):

    logger.debug("Received values: %s and %s", a, b)

    result = a + b

    logger.info("Addition completed successfully")

    return result


add_numbers(10, 20)
```

Example output:

```text
DEBUG - Received values: 10 and 20
INFO - Addition completed successfully
```

### Logging Levels

| Level | Purpose |
|---|---|
| DEBUG | Detailed information for debugging |
| INFO | Normal application events |
| WARNING | Unexpected situations |
| ERROR | Operation failures |
| CRITICAL | Serious application failures |

### Important Logging Practices

- Use meaningful log messages.
- Include request or correlation IDs when available.
- Avoid logging passwords and access tokens.
- Do not expose sensitive customer information.
- Use appropriate logging levels.
- Keep logs structured in production systems.

## 13. Debugging MCP Communication

MCP communication uses structured messages.

Understanding these messages helps identify protocol problems.

For example, an MCP client may send a tool call request.

Illustrative JSON-RPC request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "add_numbers",
    "arguments": {
      "a": 10,
      "b": 20
    }
  }
}
```

The server processes the request and returns a response.

Illustrative JSON-RPC response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "30"
      }
    ],
    "isError": false
  }
}
```

When debugging communication, check:

1. Is the request valid?
2. Is the method supported?
3. Are the required parameters present?
4. Does the response match the request ID?
5. Is the server returning a valid response?
6. Is the result marked as an error?

**Important:** Modern MCP SDK implementations manage much of the protocol messaging automatically. You generally do not need to construct JSON-RPC messages manually when using the high-level SDK.

## 14. Debugging STDIO Transport

STDIO transport allows an MCP client to communicate with a local MCP server process using standard input and standard output.

It is commonly used for local MCP servers.

### Important STDIO Rules

- Protocol messages are exchanged through standard input and standard output.
- Standard output must be reserved for MCP protocol messages.
- Debug messages should be written to standard error.
- The server process must remain available while the client uses it.

### Incorrect Example

```python
print("Server started successfully")
```

If this writes to standard output, it can interfere with MCP protocol communication.

### Better Example

```python
import sys

print(
    "Server started successfully",
    file=sys.stderr
)
```

This sends the message to standard error.

### Common STDIO Problems

| Problem | Solution |
|---|---|
| Invalid protocol messages | Check standard output for unwanted text |
| Server exits immediately | Check startup errors and process lifecycle |
| Client cannot start server | Verify command and working directory |
| Missing dependencies | Install the required packages |
| No tool response | Check server logs and tool implementation |

## 15. Debugging Streamable HTTP Transport

Streamable HTTP is the recommended HTTP transport for MCP.

It allows communication between clients and remote MCP servers using HTTP.

Common debugging areas include:

- Incorrect server URL.
- HTTP connection failures.
- Invalid authorization headers.
- Unsupported request methods.
- Server-side errors.
- Session management problems when stateful sessions are used.
- Network and proxy configuration.

### Example

Suppose an MCP client connects to:

```text
https://mcp.example.com/mcp
```

But the request fails.

Check:

1. Is the server URL correct?
2. Is the endpoint available?
3. Is HTTPS configured correctly?
4. Does the server require authentication?
5. Is the access token valid?
6. Is the server returning the expected HTTP response?
7. Are reverse proxies configured correctly?

Do not assume every HTTP failure is an MCP protocol error. First identify whether the failure happened at the HTTP, authorization, transport, or MCP protocol level.

## 16. What Is MCP Inspector?

MCP Inspector is an interactive developer tool used to inspect and test MCP servers.

It helps developers understand how an MCP server behaves without needing to build a complete AI application first.

Using MCP Inspector, developers can:

- Connect to an MCP server.
- View available tools.
- Inspect tool input schemas.
- Execute tools manually.
- View tool results.
- Inspect resources.
- Test prompts.
- Investigate server communication.

### Why Is MCP Inspector Useful?

Imagine that you created an MCP server with five tools.

Before integrating it with an AI agent, you want to verify that all five tools work correctly.

MCP Inspector allows you to connect to the server and test the tools directly.

This helps identify problems early.

We will explore MCP Inspector in detail in the next topic.

## 17. Testing Authentication and Authorization

Security testing is important for MCP applications that expose protected tools or resources.

Consider an MCP server with these tools:

```text
get_customer
update_customer
delete_customer
```

Different users have different permissions.

Testing should verify that:

- Valid tokens are accepted.
- Invalid tokens are rejected.
- Expired tokens are rejected.
- Incorrect token audiences are rejected.
- Users cannot access tools outside their permissions.
- Users cannot access another user's private records without permission.

### Example Test Scenarios

| Test | Expected Result |
|---|---|
| Valid token with read permission | Read operation allowed |
| Missing token | Authentication required |
| Expired token | Request rejected |
| Read-only user calls delete tool | Permission denied |
| User requests another user's private data | Access denied unless explicitly permitted |

Security testing should also verify that error messages do not expose tokens, secrets, or internal implementation details.

## 18. Testing External API Integration

Many MCP tools depend on external APIs.

For example:

```text
MCP Tool
   |
   v
External API
   |
   v
API Response
```

Testing should cover:

- Successful API responses.
- Invalid API credentials.
- API timeouts.
- Rate limits.
- Server errors.
- Unexpected response formats.
- Network interruptions.

### Mocking External APIs

A mock replaces a real external service with a controlled test implementation.

This allows developers to test different scenarios without depending on a live API.

Example using Python's `unittest.mock`:

```python
from unittest.mock import patch

import requests


def get_data():

    response = requests.get(
        "https://api.example.com/data",
        timeout=5
    )

    response.raise_for_status()

    return response.json()


@patch("requests.get")
def test_get_data(mock_get):

    mock_get.return_value.json.return_value = {
        "status": "success"
    }

    mock_get.return_value.raise_for_status.return_value = None

    result = get_data()

    assert result["status"] == "success"
```

Mocking makes tests more predictable and helps developers test both successful and unsuccessful API responses.

## 19. Testing Databases

Database testing verifies whether MCP tools correctly interact with their databases.

Important test cases include:

- Successful database connection.
- Correct data retrieval.
- Correct record insertion.
- Correct record updates.
- Missing records.
- Invalid queries.
- Transaction failures.
- Database disconnections.

### Example

Suppose an MCP tool retrieves a customer by ID.

You should test:

```text
Test 1:
Customer ID = 1
Expected: Customer details

Test 2:
Customer ID = 999
Expected: Customer not found

Test 3:
Customer ID = -1
Expected: Validation error
```

For reliable tests, use a separate test database or temporary database instead of modifying production data.

## 20. Debugging AI Agent and MCP Integration

When an AI agent uses MCP tools, debugging becomes more complex because multiple systems are involved.

Consider this workflow:

```text
User Request
     |
     v
AI Agent
     |
     v
LLM Selects Tool
     |
     v
MCP Client
     |
     v
MCP Server
     |
     v
Tool Execution
     |
     v
External Service
```

A failure can occur at any stage.

### Common Problems

1. The model selects the wrong tool.
2. The model generates incorrect arguments.
3. The MCP client cannot connect to the server.
4. The MCP server rejects the request.
5. The tool encounters an execution error.
6. The external service returns an invalid response.
7. The agent incorrectly interprets the tool result.

### Debugging Approach

Check each stage separately.

| Component | What to Check |
|---|---|
| LLM | Tool selection and generated arguments |
| MCP Client | Connection and request handling |
| MCP Server | Tool registration and execution |
| Tool | Business logic and input validation |
| External Service | API response and availability |
| Agent | Interpretation of tool results |

This makes it easier to identify the actual source of a problem.

## 21. Common Testing and Debugging Tools

Several tools can help developers test and debug MCP applications.

### 1. Pytest

<text>Purpose:</text> Automated Python testing.

Useful for:

- Unit testing.
- Integration testing.
- Test fixtures.
- Exception testing.

Official documentation:

https://docs.pytest.org/

### 2. MCP Inspector

<text>Purpose:</text> Interactive MCP server inspection and testing.

Useful for:

- Testing tools.
- Inspecting resources.
- Inspecting prompts.
- Viewing tool schemas.

Official repository:

https://github.com/modelcontextprotocol/inspector

### 3. Python Logging

<text>Purpose:</text> Recording application events and failures.

Useful for:

- Debugging tool execution.
- Tracking errors.
- Monitoring application behavior.

Documentation:

https://docs.python.org/3/library/logging.html

### 4. Python Debugger (PDB)

<text>Purpose:</text> Debugging Python code step by step.

Example:

```python
def add_numbers(a, b):

    breakpoint()

    return a + b
```

When execution reaches `breakpoint()`, Python enters the debugger.

Useful commands:

| Command | Purpose |
|---|---|
| `n` | Execute next line |
| `s` | Step into a function |
| `c` | Continue execution |
| `p variable` | Print a variable |
| `q` | Quit debugger |

Documentation:

https://docs.python.org/3/library/pdb.html

### 5. HTTP Testing Tools

Tools such as Postman and curl can help inspect HTTP requests and responses when debugging remote MCP servers.

However, MCP clients and protocol-aware tools should be preferred for testing complete MCP interactions.

## 22. Best Practices for MCP Testing and Debugging

Follow these practices:

1. Write unit tests for individual functions.
2. Test MCP client-server communication.
3. Test tools, resources, and prompts separately.
4. Validate input and output schemas.
5. Test expected failure scenarios.
6. Use separate test databases.
7. Mock external APIs when appropriate.
8. Use structured logging.
9. Avoid logging sensitive information.
10. Test authentication and authorization.
11. Configure request timeouts.
12. Test server startup and shutdown.
13. Verify STDIO output does not contain debugging messages.
14. Test both successful and unsuccessful tool calls.
15. Monitor performance under different workloads.
16. Use MCP Inspector during development.
17. Test complete workflows before deployment.
18. Automate tests so that code changes do not silently break existing functionality.

## 23. Practical Testing Workflow for an MCP Project

When building an MCP application, follow this testing workflow.

```text
Step 1: Develop MCP Server
          |
          v
Step 2: Test Individual Functions
          |
          v
Step 3: Test Tool Registration
          |
          v
Step 4: Test MCP Client Connection
          |
          v
Step 5: Test Tool Execution
          |
          v
Step 6: Test Resources and Prompts
          |
          v
Step 7: Test Error Handling
          |
          v
Step 8: Test Authentication and Security
          |
          v
Step 9: Test Complete Application
          |
          v
Step 10: Fix Bugs and Retest
          |
          v
       Deployment
```

This workflow helps identify problems before the application reaches production.

## 24. Interview Questions and Answers

### Q1. What is testing?

Testing is the process of verifying whether an application behaves according to its requirements.

### Q2. What is debugging?

Debugging is the process of identifying and fixing problems in an application.

### Q3. What is the difference between testing and debugging?

Testing identifies whether something is wrong. Debugging investigates the cause and fixes the problem.

### Q4. What is unit testing?

Unit testing checks individual functions or components independently.

### Q5. What is integration testing?

Integration testing checks whether multiple components work correctly together.

### Q6. What is end-to-end testing?

End-to-end testing verifies the complete application workflow from the initial request to the final result.

### Q7. What is Pytest?

Pytest is a Python testing framework used to write and execute automated tests.

### Q8. Why is MCP Inspector useful?

MCP Inspector allows developers to connect to MCP servers, inspect available capabilities, execute tools, and investigate their responses.

### Q9. How do you test an MCP tool?

I test its input validation, expected output, error handling, and execution through an MCP client.

### Q10. How do you debug an MCP server that does not start?

I check the startup command, dependencies, working directory, configuration, and server logs.

### Q11. How do you debug a tool that is not found?

I check whether the tool is registered correctly and whether its name matches the name requested by the client.

### Q12. What is mocking?

Mocking replaces a real dependency with a controlled test implementation.

### Q13. Why is mocking useful?

It allows developers to test application behavior without depending on external services or real databases.

### Q14. How do you test an external API integration?

I test successful responses, error responses, timeouts, rate limits, and invalid response formats. I also use mocks for predictable automated tests.

### Q15. Why should debugging messages not be printed to STDOUT in an STDIO MCP server?

Because STDOUT is used for MCP protocol communication. Extra text can interfere with protocol messages.

### Q16. What is a test fixture?

A test fixture provides reusable setup and cleanup for tests, such as creating a temporary database or preparing test data.

### Q17. What is regression testing?

Regression testing checks that existing functionality still works after code changes.

### Q18. What is security testing in MCP?

It verifies that MCP tools and resources are protected against unauthorized access, invalid credentials, malicious inputs, and other security problems.

### Q19. How do you debug an AI agent that calls the wrong MCP tool?

I inspect the available tool definitions, descriptions, model-generated tool selection, arguments, and agent workflow to identify where the incorrect decision occurs.

### Q20. Why should MCP applications have automated tests?

Automated tests help detect bugs early, verify expected behavior, and prevent existing functionality from breaking when code changes.

## 25. Summary

Testing and debugging help developers build reliable MCP applications.

Key takeaways:

- Testing verifies that application components work correctly.
- Debugging identifies and fixes problems.
- Unit testing checks individual functions.
- Integration testing checks communication between components.
- End-to-end testing verifies complete workflows.
- Pytest is useful for automating Python tests.
- MCP Inspector helps inspect and test MCP servers.
- Logging helps investigate application failures.
- Mocking makes external integrations easier to test.
- Security testing verifies authentication and authorization.
- AI agent workflows require debugging across multiple components.

Testing should be part of the development process from the beginning, not something performed only before deployment.

## 26. Further Reading

- [MCP Inspector – GitHub Repository](https://github.com/modelcontextprotocol/inspector)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [MCP Specification](https://modelcontextprotocol.io/specification/2026-07-28)
- [Pytest Documentation](https://docs.pytest.org/)
- [Python Logging Documentation](https://docs.python.org/3/library/logging.html)
- [Python Debugger Documentation](https://docs.python.org/3/library/pdb.html)
- [Python unittest.mock](https://docs.python.org/3/library/unittest.mock.html)

---

## Next Topic

`27-mcp-inspector.md`
