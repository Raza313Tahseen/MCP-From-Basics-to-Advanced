# 16. MCP Development Environment

## What Is an MCP Development Environment?

An **MCP development environment** is a collection of software, tools, libraries, and configurations required to build, test, and run Model Context Protocol applications.

Before building an MCP server or client, we need to prepare our development environment.

For this learning journey, we will use **Python** because it provides an official MCP SDK and makes it easy to build MCP servers and clients.

In this topic, we will learn:

- Required software and tools.
- Python environment setup.
- MCP SDK installation.
- Project structure.
- MCP Inspector.
- How to verify the installation.

---

## 1. Required Software and Tools

We need a few tools to start developing MCP applications.

| Tool | Purpose |
|---|---|
| Python 3.11+ | Programming language |
| VS Code | Code editor |
| uv | Python project and dependency management |
| MCP Python SDK | Build MCP servers and clients |
| MCP Inspector | Test and debug MCP servers |
| Git and GitHub | Version control and project hosting |
| Terminal / PowerShell | Run commands and applications |

### A. Python

<escape> </escape> <Link url="https://www.python.org/downloads/" title="Download Python"/>

Python is the programming language we will use to build MCP applications.

We need Python 3.11 or higher for the current official Python SDK.

Check the installed version:

```bash
python --version
```

If your system uses the Python launcher on Windows, you can also run:

```powershell
py --version
```

### B. Visual Studio Code

<Link url="https://code.visualstudio.com/" title="Download VS Code"/>

VS Code is a code editor where we will create and manage our Python files.

Useful extensions:

- Python
- Pylance
- Python Debugger

### C. uv

<Link url="https://docs.astral.sh/uv/" title="uv Documentation"/>

`uv` is a fast Python package and project manager.

It helps us:

- Create Python projects.
- Create virtual environments.
- Install dependencies.
- Manage package versions.
- Run Python applications.

We will use `uv` throughout this repository.

### D. MCP Python SDK

<Link url="https://py.sdk.modelcontextprotocol.io/" title="Official MCP Python SDK"/>

The MCP Python SDK provides the functionality required to build MCP servers and clients.

It handles many protocol-level operations, including:

- Request and response handling.
- Tool registration.
- Resource registration.
- Prompt registration.
- Transport communication.
- Input validation.

We do not need to implement the entire MCP protocol manually.

---

## 2. Install Python

First, check whether Python is installed.

Open PowerShell or the VS Code terminal:

```powershell
python --version
```

Expected output:

```text
Python 3.11.x
```

The exact version may be different.

If Python is not installed, download it from the official Python website.

After installation, verify it again.

---

## 3. Install uv

We will use `uv` to manage our Python project.

On Windows, open PowerShell and run:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Restart your terminal after installation.

Verify that uv is installed:

```powershell
uv --version
```

You should see the installed uv version.

---

## 4. Create Your First MCP Project

Now let's create a project for learning MCP development.

### Step 1: Create a project

Open PowerShell and run:

```powershell
uv init mcp-learning
```

This creates a new Python project named `mcp-learning`.

### Step 2: Open the project directory

```powershell
cd mcp-learning
```

### Step 3: Open the project in VS Code

```powershell
code .
```

Now the project is open in VS Code.

### Step 4: Create a virtual environment

Run:

```powershell
uv venv
```

This creates a `.venv` directory.

A virtual environment keeps project dependencies separate from other Python projects.

### Step 5: Install the MCP SDK

Run:

```powershell
uv add "mcp[cli]"
```

This installs the official MCP Python SDK along with its command-line development tools.

The `[cli]` extra provides commands such as:

- `mcp dev`
- `mcp run`
- `mcp install`

We will use these commands in later topics.

---

## 5. Understanding the Project Structure

After creating the project, your directory may look like this:

```text
mcp-learning/
│
├── .venv/
│
├── .python-version
│
├── main.py
│
├── pyproject.toml
│
├── uv.lock
│
└── README.md
```

Let's understand the important files.

| File / Folder | Purpose |
|---|---|
| `.venv/` | Stores the virtual environment |
| `.python-version` | Specifies the Python version |
| `main.py` | Main Python application file |
| `pyproject.toml` | Stores project configuration and dependencies |
| `uv.lock` | Locks dependency versions |
| `README.md` | Project documentation |

The exact generated files may vary depending on the uv version and project configuration.

---

## 6. Install and Understand the MCP Python SDK

The MCP Python SDK is the main library we will use.

We installed it using:

```powershell
uv add "mcp[cli]"
```

To check the installed package:

```powershell
uv pip show mcp
```

You can also check the available MCP CLI commands:

```powershell
uv run mcp --help
```

### What Does the SDK Provide?

The SDK gives us high-level interfaces for working with MCP.

For example:

```python
from mcp.server import MCPServer
```

This imports the server interface from the current Python SDK v2.

We will use it to create MCP servers in the upcoming topics.

**Important:** The current official Python SDK is in the v2 release line. Older tutorials may use the v1 API, which has different imports and implementation patterns. Avoid mixing v1 and v2 examples in the same project.

---

## 7. Understanding MCP Inspector

<Link url="https://modelcontextprotocol.io/docs/tools/inspector" title="MCP Inspector Documentation"/>

MCP Inspector is a graphical development tool used to inspect and test MCP servers.

It helps developers understand whether their MCP server is working correctly.

### What Can We Do With MCP Inspector?

- Connect to an MCP server.
- Discover available tools.
- Execute tools with input arguments.
- Explore resources.
- Inspect prompts.
- View server responses.
- Identify development issues.

### Example

Imagine we create an MCP server with a tool named `add`.

The tool accepts two numbers:

```python
def add(a: int, b: int) -> int:
    return a + b
```

Using MCP Inspector, we can call:

```text
a = 10
b = 20
```

Expected result:

```text
30
```

This allows us to test the server without building a complete AI application.

We will use MCP Inspector when we build our first MCP server.

---

## 8. Install Useful Development Dependencies

Besides the MCP SDK, we may need additional packages for future projects.

Here are some useful packages:

| Package | Purpose |
|---|---|
| `mcp` | MCP server and client development |
| `python-dotenv` | Load environment variables |
| `httpx` | Make HTTP requests |
| `fastapi` | Build web APIs |
| `uvicorn` | Run ASGI applications |
| `pytest` | Write automated tests |

Install additional packages when needed:

```powershell
uv add python-dotenv httpx fastapi uvicorn pytest
```

You do not need all these packages for every MCP project.

For now, the MCP SDK is sufficient for our first basic server.

---

## 9. Environment Variables and API Keys

Some MCP applications connect to external services such as:

- Weather APIs.
- Database services.
- LLM providers.
- Third-party applications.

These services may require API keys.

We should store sensitive credentials in environment variables instead of writing them directly in source code.

### Example `.env` File

```env
WEATHER_API_KEY=your_api_key_here
LLM_API_KEY=your_api_key_here
```

Load environment variables using:

```python
import os
from dotenv import load_dotenv

load_dotenv()

api_key = os.getenv("WEATHER_API_KEY")
```

### Important Security Practices

- Never hardcode API keys in source code.
- Never upload `.env` files to GitHub.
- Add `.env` to `.gitignore`.
- Use environment variables for sensitive configuration.
- Use separate credentials for development and production.

Example `.gitignore`:

```gitignore
.venv/
.env
__pycache__/
*.pyc
```

---

## 10. Verify Your Development Environment

Before moving forward, verify that the required tools are installed.

Run these commands:

```powershell
python --version
uv --version
uv run python --version
uv pip show mcp
uv run mcp --help
```

If the commands execute successfully, your basic MCP development environment is ready.

### Environment Checklist

- [ ] Python 3.11 or higher installed.
- [ ] VS Code installed.
- [ ] uv installed.
- [ ] MCP project created.
- [ ] Virtual environment created.
- [ ] MCP Python SDK installed.
- [ ] MCP CLI available.
- [ ] `.env` excluded from Git.

---

## 11. Complete Development Workflow

Here is the workflow we will follow throughout the practical part of this repository.

```text
       DEVELOPMENT ENVIRONMENT
                 |
                 v
          Create Python Project
                 |
                 v
          Create Virtual Environment
                 |
                 v
            Install MCP SDK
                 |
                 v
           Write MCP Server
                 |
                 v
          Run MCP Server
                 |
                 v
           Open MCP Inspector
                 |
                 v
          Test Tools and Resources
                 |
                 v
          Debug and Improve
                 |
                 v
          Build MCP Client
                 |
                 v
         Connect with AI Applications
```

This workflow helps us move from basic MCP development to complete real-world applications.

---

## 12. Common Development Problems

| Problem | Possible Solution |
|---|---|
| Python command not found | Install Python and check PATH |
| uv command not found | Restart terminal or check installation |
| Module not found | Install the missing package in the project |
| Wrong Python version | Configure a compatible Python interpreter |
| Virtual environment not activated | Activate `.venv` or use `uv run` |
| MCP command not found | Install `mcp[cli]` |
| API key not loading | Check `.env` location and variable name |
| Inspector does not start | Check Node.js and npx availability |

**Tip:** When using uv, commands such as `uv run python main.py` automatically execute inside the project's managed environment.

---

## 13. Key Takeaways

- An MCP development environment contains the software and tools required for MCP development.
- Python 3.11 or higher is required by the current official Python SDK.
- VS Code is used to write and manage code.
- uv manages Python projects and dependencies.
- The MCP Python SDK provides interfaces for building servers and clients.
- MCP Inspector helps test and debug MCP servers.
- Virtual environments isolate project dependencies.
- Environment variables help protect API keys and credentials.
- The official Python SDK currently has a v2 release line, so use its current documentation.

---

## 14. Interview Questions

**Q1. What is an MCP development environment?**

It is a collection of tools, software, libraries, and configurations required to build, test, and run MCP applications.

**Q2. Which programming language are we using for MCP development?**

Python.

**Q3. What is uv?**

uv is a Python project and package manager used to create projects, manage virtual environments, and install dependencies.

**Q4. What is the MCP Python SDK?**

It is the official Python library for building MCP servers and clients.

**Q5. What is a virtual environment?**

A virtual environment provides an isolated Python environment for a project so its dependencies do not interfere with other projects.

**Q6. What is MCP Inspector?**

MCP Inspector is a graphical tool used to connect to, inspect, and test MCP servers.

**Q7. Why do we use environment variables?**

They allow us to manage configuration and sensitive values, such as API keys, without hardcoding them in source code.

**Q8. What is the purpose of `pyproject.toml`?**

It stores Python project configuration, dependency declarations, and other project metadata.

**Q9. What is the purpose of `uv.lock`?**

It records resolved dependency versions to make project installations more reproducible.

**Q10. Why should we use the official MCP SDK?**

It provides protocol implementations and high-level interfaces, reducing the need to manually handle MCP messages and communication.

---

## 15. Further Reading

- [Official MCP Documentation](https://modelcontextprotocol.io/)
- [Official MCP Python SDK](https://py.sdk.modelcontextprotocol.io/)
- [Python Downloads](https://www.python.org/downloads/)
- [uv Documentation](https://docs.astral.sh/uv/)
- [VS Code Documentation](https://code.visualstudio.com/docs)
- [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector)
- [MCP Python SDK Installation Guide](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/get-started/installation.md)

---

## Next Topic

**17. Building Your First MCP Server**

File: `17-building-your-first-mcp-server.md`
