# MCP with Databases

## 1. Introduction

One of the most useful applications of Model Context Protocol (MCP) is connecting AI applications to databases.

Databases store structured information such as:

- Customer records
- Employee information
- Product details
- Orders and transactions
- Financial records
- Application data

Normally, an AI model cannot directly access your local database or private database server.

MCP provides a standardized way to expose controlled database operations through an MCP server.

An AI application can use the MCP client to communicate with the server, discover available tools, and request database operations.

### What Is MCP Database Integration?

MCP database integration means connecting a database to an MCP server and exposing selected database operations through MCP tools and resources.

For example, an MCP server connected to a company database could expose tools such as:

- `get_customer`
- `search_products`
- `get_order_details`
- `get_sales_summary`

The AI application can request these operations through MCP instead of connecting directly to the database.

## 2. Why Do We Need MCP with Databases?

Consider an e-commerce company with thousands of customer and product records.

A user asks:

"Find the most popular products in the electronics category."

Without database integration, an AI model may not have access to the company's actual product and sales information.

With MCP database integration:

1. The user asks a question.
2. The AI application identifies the required database operation.
3. The MCP client calls an appropriate tool.
4. The MCP server validates the request.
5. The server retrieves information from the database.
6. The result is returned to the AI application.
7. The AI model generates a response using the retrieved information.

### Problems MCP Database Integration Solves

- Provides standardized access to database operations.
- Avoids giving the AI model direct database credentials.
- Makes database functionality reusable across compatible MCP hosts.
- Allows developers to expose selected operations instead of the entire database.
- Supports controlled access to structured information.
- Separates AI application logic from database implementation.

## 3. Architecture of MCP Database Integration

The architecture contains four main components:

1. User
2. AI Application
3. MCP Client and MCP Server
4. Database

### Architecture Diagram

```text
             User
               |
               v
        AI Application
               |
               v
           MCP Client
               |
          MCP Protocol
               |
               v
           MCP Server
               |
        Database Operations
               |
               v
            Database
               |
        Query Results
               |
               v
           MCP Server
               |
          MCP Client
               |
               v
        AI Application
               |
               v
          User Response
```

### Responsibilities

| Component | Responsibility |
|---|---|
| User | Asks questions |
| AI Application | Understands the request and coordinates the model |
| MCP Client | Communicates with the MCP server |
| MCP Server | Exposes controlled database operations |
| Database | Stores and retrieves information |

**Important:** The MCP server acts as an intermediary. The AI model does not need direct access to the database.

## 4. Types of Databases Used with MCP

MCP servers can be developed to work with different database technologies.

### 1. SQLite

<text> </text>

<badge color="success">Beginner friendly</badge>

<AsyncImage query="SQLite database logo" aspectRatio="16:5" fit="contain"/>

SQLite is a lightweight relational database that stores information in a local file.

Common use cases:

- Local applications
- Prototypes
- Small projects
- Testing and learning

Python provides the built-in `sqlite3` module, so you do not need to install a separate database server.

### 2. PostgreSQL

<AsyncImage query="PostgreSQL database elephant logo" aspectRatio="16:5" fit="contain"/>

PostgreSQL is an open-source relational database used in many production applications.

Common use cases:

- Business applications
- Financial systems
- Large datasets
- Applications requiring advanced SQL features

Python libraries such as `psycopg` can connect Python applications to PostgreSQL.

### 3. MySQL

<AsyncImage query="MySQL database logo" aspectRatio="16:5" fit="contain"/>

MySQL is a widely used relational database.

Common use cases:

- Web applications
- E-commerce platforms
- Customer management systems
- Content management systems

Python applications can connect to MySQL using database drivers such as `mysql-connector-python`.

### 4. MongoDB

<AsyncImage query="MongoDB green leaf logo" aspectRatio="16:5" fit="contain"/>

MongoDB is a document-oriented NoSQL database.

It stores data in flexible document structures rather than traditional relational tables.

Common use cases:

- Flexible application data
- Product catalogs
- Content management
- Event and log storage

Python applications can connect to MongoDB using the PyMongo library.

### Database Comparison

| Database | Type | Common Python Library |
|---|---|---|
| SQLite | Relational | `sqlite3` |
| PostgreSQL | Relational | `psycopg` |
| MySQL | Relational | `mysql-connector-python` |
| MongoDB | Document NoSQL | `pymongo` |

The MCP protocol does not depend on a particular database. The MCP server handles the database-specific connection and operations.

## 5. How MCP Interacts with a Database

Let's understand the process using an example.

Suppose a company has a database containing customer records.

A user asks:

"Find the details of customer with ID 101."

The MCP workflow looks like this:

**Step 1: User Request**

The user submits a question through an AI application.

**Step 2: AI Application**

The model identifies that it needs customer information.

**Step 3: Tool Discovery**

The MCP client discovers an available tool:

```text
get_customer(customer_id)
```

**Step 4: Tool Call**

The client sends the tool request to the MCP server.

Example arguments:

```json
{
  "customer_id": 101
}
```

**Step 5: Database Query**

The MCP server executes a database query.

```sql
SELECT id, name, email
FROM customers
WHERE id = ?;
```

**Step 6: Database Response**

The database returns the matching customer record.

**Step 7: MCP Response**

The MCP server returns the result to the client.

**Step 8: AI Response**

The AI application uses the returned information to answer the user.

This process allows AI applications to work with actual database information.

## 6. Setting Up the Development Environment

We will use:

- Python
- MCP Python SDK
- SQLite
- `sqlite3`
- `uv`

### Step 1: Create a Project

Open PowerShell or the VS Code terminal.

```powershell
mkdir mcp-database-project
cd mcp-database-project
```

### Step 2: Initialize the Python Project

```powershell
uv init
```

### Step 3: Install MCP

```powershell
uv add "mcp[cli]"
```

SQLite is included with Python, so no separate installation is required.

### Step 4: Create the Project Structure

```text
mcp-database-project/
│
├── server.py
├── setup_database.py
├── database.db
│
├── pyproject.toml
└── README.md
```

We will create the database using `setup_database.py` and expose its operations through `server.py`.

## 7. Creating a SQLite Database

Before connecting MCP to SQLite, we need a database containing sample data.

Create a file named `setup_database.py`.

```python
import sqlite3

def create_database():

    connection = sqlite3.connect("database.db")

    cursor = connection.cursor()

    cursor.execute("""
        CREATE TABLE IF NOT EXISTS employees (
            id INTEGER PRIMARY KEY,
            name TEXT NOT NULL,
            department TEXT NOT NULL,
            salary REAL NOT NULL
        )
    """)

    employees = [
        (1, "Rahul", "Engineering", 60000),
        (2, "Priya", "Data Science", 75000),
        (3, "Aman", "HR", 45000),
        (4, "Sara", "Engineering", 80000)
    ]

    cursor.executemany("""
        INSERT OR REPLACE INTO employees
        (id, name, department, salary)
        VALUES (?, ?, ?, ?)
    """, employees)

    connection.commit()

    connection.close()

    print("Database created successfully!")

if __name__ == "__main__":
    create_database()
```

### Run the Script

```powershell
uv run python setup_database.py
```

Expected output:

```text
Database created successfully!
```

A file named `database.db` will be created.

### Understanding the Database

Our database contains an `employees` table.

| ID | Name | Department | Salary |
|---|---|---|---:|
| 1 | Rahul | Engineering | 60000 |
| 2 | Priya | Data Science | 75000 |
| 3 | Aman | HR | 45000 |
| 4 | Sara | Engineering | 80000 |

We will expose selected operations on this table through MCP.

## 8. Building an MCP Server Connected to SQLite

Now create `server.py`.

We will expose three tools:

1. `get_all_employees`
2. `get_employee_by_id`
3. `get_employees_by_department`

We will also expose the employee table schema as a resource.

### Complete Code

```python
import sqlite3
from pathlib import Path

from mcp.server import MCPServer

mcp = MCPServer("Employee Database Server")

DB_PATH = Path(__file__).parent / "database.db"


def get_connection():
    return sqlite3.connect(DB_PATH)


@mcp.tool()
def get_all_employees() -> list[dict]:
    """Get all employee records from the database."""

    connection = get_connection()
    connection.row_factory = sqlite3.Row

    try:
        cursor = connection.cursor()

        cursor.execute("""
            SELECT id, name, department, salary
            FROM employees
            ORDER BY id
        """)

        return [dict(row) for row in cursor.fetchall()]

    finally:
        connection.close()


@mcp.tool()
def get_employee_by_id(employee_id: int) -> dict:
    """Get an employee using their ID."""

    connection = get_connection()
    connection.row_factory = sqlite3.Row

    try:
        cursor = connection.cursor()

        cursor.execute("""
            SELECT id, name, department, salary
            FROM employees
            WHERE id = ?
        """, (employee_id,))

        employee = cursor.fetchone()

        if employee is None:
            return {"error": "Employee not found"}

        return dict(employee)

    finally:
        connection.close()


@mcp.tool()
def get_employees_by_department(department: str) -> list[dict]:
    """Find employees belonging to a department."""

    connection = get_connection()
    connection.row_factory = sqlite3.Row

    try:
        cursor = connection.cursor()

        cursor.execute("""
            SELECT id, name, department, salary
            FROM employees
            WHERE department = ?
            ORDER BY id
        """, (department,))

        return [dict(row) for row in cursor.fetchall()]

    finally:
        connection.close()


@mcp.resource("database://employees/schema")
def get_employee_schema() -> str:
    """Get the schema of the employee database table."""

    connection = get_connection()

    try:
        cursor = connection.cursor()

        cursor.execute("""
            SELECT sql
            FROM sqlite_master
            WHERE type = 'table'
            AND name = 'employees'
        """)

        result = cursor.fetchone()

        return result[0] if result else "Table not found"

    finally:
        connection.close()
```

### Understanding the Code

**1. Creating the MCP Server**

```python
from mcp.server import MCPServer

mcp = MCPServer("Employee Database Server")
```

This creates an MCP server that will expose database operations.

**2. Connecting to SQLite**

```python
def get_connection():
    return sqlite3.connect(DB_PATH)
```

This function creates a database connection whenever an operation needs access to SQLite.

**3. Creating an MCP Tool**

```python
@mcp.tool()
def get_all_employees() -> list[dict]:
```

The `@mcp.tool()` decorator exposes the Python function as an MCP tool.

**4. Executing SQL**

```python
cursor.execute("""
    SELECT id, name, department, salary
    FROM employees
""")
```

This retrieves employee records from the database.

**5. Using Parameterized Queries**

```python
cursor.execute(
    "SELECT * FROM employees WHERE id = ?",
    (employee_id,)
)
```

The `?` placeholder safely binds the employee ID as a query parameter.

It helps prevent SQL injection caused by directly inserting untrusted input into SQL strings.

**6. Creating a Resource**

```python
@mcp.resource("database://employees/schema")
def get_employee_schema() -> str:
```

This exposes database schema information as an MCP resource.

The resource allows an MCP client to inspect the structure of the employee table.

## 9. Running the MCP Database Server

Make sure you have already created `database.db`.

Run the MCP server:

```powershell
uv run mcp dev server.py
```

This starts the development workflow and opens MCP Inspector.

You can also run the server directly:

```powershell
uv run mcp run server.py
```

Use the Inspector workflow when you want to interactively test the server.

## 10. Testing the Database Tools

Open MCP Inspector and connect to the Employee Database Server.

You should find the following tools:

```text
get_all_employees
get_employee_by_id
get_employees_by_department
```

### Test 1: Get All Employees

Select:

```text
get_all_employees
```

No arguments are required.

Expected result:

```json
[
  {
    "id": 1,
    "name": "Rahul",
    "department": "Engineering",
    "salary": 60000
  },
  {
    "id": 2,
    "name": "Priya",
    "department": "Data Science",
    "salary": 75000
  },
  {
    "id": 3,
    "name": "Aman",
    "department": "HR",
    "salary": 45000
  },
  {
    "id": 4,
    "name": "Sara",
    "department": "Engineering",
    "salary": 80000
  }
]
```

### Test 2: Get Employee by ID

Select:

```text
get_employee_by_id
```

Provide:

```json
{
  "employee_id": 2
}
```

Expected result:

```json
{
  "id": 2,
  "name": "Priya",
  "department": "Data Science",
  "salary": 75000
}
```

### Test 3: Search by Department

Select:

```text
get_employees_by_department
```

Provide:

```json
{
  "department": "Engineering"
}
```

Expected result:

```json
[
  {
    "id": 1,
    "name": "Rahul",
    "department": "Engineering",
    "salary": 60000
  },
  {
    "id": 4,
    "name": "Sara",
    "department": "Engineering",
    "salary": 80000
  }
]
```

### Test 4: Inspect the Database Schema

Open the Resources section.

Find:

```text
database://employees/schema
```

Read the resource to inspect the employee table definition.

You have now connected an SQLite database to an MCP server and tested its tools and resource.

## 11. Connecting MCP Database Tools to an AI Application

So far, we have used MCP Inspector to test database operations.

Now imagine connecting the same MCP server to an AI application.

The user asks:

"How many employees work in the Engineering department?"

The AI application can discover and call:

```text
get_employees_by_department
```

With these arguments:

```json
{
  "department": "Engineering"
}
```

The MCP server retrieves the matching employees and returns the result.

The AI model can then generate a natural-language response:

```text
There are 2 employees in the Engineering department:

1. Rahul
2. Sara
```

This is one of the main benefits of MCP database integration: users can interact with structured database information through natural language.

**Important:** MCP provides the communication and tool interface. The AI application still needs an LLM and logic to decide when to call the database tools.

## 12. Connecting MCP with PostgreSQL

The same architecture can be used with PostgreSQL.

The main difference is the database connection and query execution code.

Install the PostgreSQL driver:

```powershell
uv add "psycopg[binary]"
```

Example connection:

```python
import psycopg
import os

def get_connection():

    return psycopg.connect(
        os.environ["DATABASE_URL"]
    )
```

Example query:

```python
def get_customers():

    connection = get_connection()

    try:
        with connection.cursor() as cursor:

            cursor.execute("""
                SELECT id, name, email
                FROM customers
                ORDER BY id
                LIMIT 100
            """)

            return cursor.fetchall()

    finally:
        connection.close()
```

This database function can be exposed through an MCP tool.

For a real application, configure the database connection string through environment variables rather than writing credentials directly in source code.

## 13. Connecting MCP with MongoDB

MCP can also expose data stored in MongoDB.

Install PyMongo:

```powershell
uv add pymongo
```

Example connection:

```python
from pymongo import MongoClient
import os

client = MongoClient(os.environ["MONGODB_URI"])

database = client["company"]

employees = database["employees"]
```

Example database operation:

```python
def get_employee(employee_id: int):

    employee = employees.find_one(
        {"id": employee_id},
        {"_id": 0}
    )

    if employee is None:
        return {"error": "Employee not found"}

    return employee
```

You can expose this function through an MCP tool:

```python
@mcp.tool()
def get_employee_by_id(employee_id: int) -> dict:
    """Find an employee by ID in MongoDB."""

    return get_employee(employee_id)
```

The MCP interface remains similar even though the underlying database is different.

## 14. Database Operations: Tools vs Resources

One important design decision is choosing whether a database operation should be exposed as a tool or a resource.

| Database Operation | MCP Primitive |
|---|---|
| Get database schema | Resource |
| Read a known dataset | Resource |
| Search customers | Tool |
| Calculate sales totals | Tool |
| Insert a new record | Tool |
| Update customer information | Tool |
| Delete a record | Tool |

### When to Use Tools

Use tools when the operation requires:

- User-provided arguments.
- Searching or filtering.
- Calculations.
- Creating, updating, or deleting records.
- Executing a controlled database operation.

### When to Use Resources

Use resources when you want to expose:

- Database schema.
- Table descriptions.
- Reference information.
- Readable datasets.
- Database metadata.

A resource should primarily provide context and data. Operations that modify database state should be exposed through appropriately controlled tools.

## 15. Database Security Best Practices

Database security is extremely important when connecting databases to AI applications.

An AI model may request an operation based on user input, so the MCP server must enforce security independently of the model.

### 1. Use Parameterized Queries

Avoid:

```python
query = f"SELECT * FROM employees WHERE id = {employee_id}"
```

Prefer:

```python
cursor.execute(
    "SELECT * FROM employees WHERE id = ?",
    (employee_id,)
)
```

Parameterized queries prevent untrusted values from being interpreted as SQL code.

### 2. Use Read-Only Access When Possible

If the AI application only needs to retrieve information, use a database account with read-only permissions.

Do not give unnecessary write or administrative privileges.

### 3. Avoid Arbitrary SQL Execution

Do not expose unrestricted SQL execution to an LLM or an untrusted user.

Instead, create specific tools such as:

```text
get_employee_by_id
search_products
get_sales_summary
```

These tools limit the operations that can be requested.

### 4. Validate Input

Validate:

- IDs
- Search terms
- Date ranges
- Pagination limits
- Allowed filters

Never assume that input generated by an AI model is automatically safe.

### 5. Protect Credentials

Store database credentials in environment variables or a secure secret manager.

Never commit credentials to GitHub.

### 6. Apply Access Control

Check whether the authenticated user is allowed to access the requested records.

Do not rely only on tool descriptions or the LLM's instructions for authorization.

### 7. Limit Query Results

Avoid returning an entire large table.

Use:

- Pagination
- Maximum result limits
- Specific columns
- Filtering
- Query timeouts

### 8. Handle Errors Carefully

Do not expose database passwords, internal connection strings, or sensitive SQL details in error messages.

### 9. Use Transactions for Writes

For operations that modify multiple records, use database transactions so incomplete operations can be rolled back.

### 10. Audit Important Operations

Record important actions, including:

- Who requested an operation.
- Which tool was called.
- Which records were affected.
- Whether the operation succeeded.

Avoid logging sensitive personal information unnecessarily.

## 16. Common Challenges

| Challenge | Solution |
|---|---|
| Database connection failure | Verify credentials, host, and database availability |
| Missing database file | Check the configured SQLite path |
| SQL injection | Use parameterized queries |
| Slow database queries | Add indexes and optimize queries |
| Too many returned records | Add pagination and result limits |
| Unauthorized data access | Apply authentication and database permissions |
| Connection leaks | Close connections or use managed connection pools |
| Incorrect results | Validate SQL logic and test database operations |
| Database unavailable | Implement timeouts and controlled error handling |

## 17. Real-World Applications

### 1. AI Customer Support

An MCP server can expose tools to retrieve customer records, order status, and delivery information.

### 2. AI Business Intelligence

An AI assistant can retrieve sales figures, calculate revenue, and summarize business performance.

### 3. AI HR Assistant

An HR assistant can search employee records, departments, and approved employee information.

### 4. AI E-commerce Assistant

An AI application can retrieve product details, inventory availability, and order information.

### 5. AI Financial Assistant

An application can retrieve authorized transaction records and generate financial summaries.

### 6. AI Data Analyst

An AI assistant can interact with databases through predefined query tools and help users understand structured information.

## 18. Best Practices for Building MCP Database Servers

1. Start with a small set of database tools.
2. Use clear tool names and descriptions.
3. Keep database logic separate from MCP server logic as the project grows.
4. Use parameterized SQL queries.
5. Validate every input.
6. Apply least-privilege database permissions.
7. Avoid unrestricted SQL execution.
8. Use pagination for large datasets.
9. Handle connection failures and query timeouts.
10. Test tools using MCP Inspector.
11. Write automated database tests.
12. Protect sensitive information.
13. Use transactions for important write operations.
14. Monitor database performance.
15. Document every exposed database operation.

## 19. Interview Questions and Answers

### Q1. What is MCP database integration?

It is the process of connecting a database to an MCP server and exposing selected database operations through MCP tools and resources.

### Q2. Why do we use MCP with databases?

It allows AI applications to access structured database information through a standardized interface without requiring the AI model to connect directly to the database.

### Q3. Can MCP work with SQLite?

Yes. An MCP server can connect to SQLite using Python's built-in `sqlite3` module and expose database operations as tools or resources.

### Q4. Can MCP connect to PostgreSQL and MySQL?

Yes. MCP servers can connect to different databases using their respective database drivers.

### Q5. Can MCP work with NoSQL databases?

Yes. An MCP server can connect to databases such as MongoDB and expose document operations through MCP tools.

### Q6. What is the difference between database tools and resources?

Tools perform operations such as searching, inserting, updating, and deleting records. Resources expose readable information such as database schemas and reference data.

### Q7. What is SQL injection?

SQL injection is a security vulnerability where untrusted input changes the intended SQL query.

Parameterized queries help prevent this problem.

### Q8. Why should we avoid unrestricted SQL execution?

An unrestricted SQL tool may allow an AI application or user to execute unauthorized queries, modify data, or access sensitive information.

### Q9. What is a read-only database connection?

It is a database connection that allows reading data but does not permit modifications.

It is useful when an AI application only needs to retrieve information.

### Q10. How do you prevent database connection leaks?

Close connections reliably using `try/finally`, context managers, or managed connection pools.

### Q11. How do you handle large database results?

Use pagination, filtering, result limits, and selective column retrieval.

### Q12. Does MCP replace SQL?

No. MCP provides a standardized communication interface. SQL is still used to interact with relational databases.

### Q13. Does MCP replace database drivers?

No. Database drivers are still needed to connect the MCP server to the underlying database.

### Q14. Can an LLM directly access a database through MCP?

The LLM does not directly connect to the database. The AI application uses an MCP client to invoke tools exposed by an MCP server.

### Q15. How would you build a secure MCP database server?

I would expose specific database operations, validate inputs, use parameterized queries, apply least-privilege permissions, protect credentials, limit returned records, and test the server thoroughly.

## 20. Summary

In this topic, we learned:

- What MCP database integration means.
- Why AI applications need database access.
- How MCP communicates with databases.
- Different database technologies supported through custom MCP servers.
- How to create a SQLite database.
- How to build an MCP server connected to SQLite.
- How to expose database operations as tools.
- How to expose database schema as a resource.
- How to test database tools using MCP Inspector.
- How to connect MCP with PostgreSQL and MongoDB.
- Database security and best practices.
- Real-world applications and interview questions.

**Key takeaway:** MCP connects AI applications with databases through a standardized tool and resource interface. The MCP server controls how database operations are executed, validated, and protected.

## 21. Further Reading

- [Official MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [Official MCP Documentation](https://modelcontextprotocol.io/)
- [MCP Reference Servers](https://github.com/modelcontextprotocol/servers)
- [Python SQLite Documentation](https://docs.python.org/3/library/sqlite3.html)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [MongoDB Python Documentation](https://www.mongodb.com/docs/languages/python/pymongo-driver/current/)

---

## Next Topic

`29-mcp-with-external-apis.md`
