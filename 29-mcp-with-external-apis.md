# MCP with External APIs

## 1. Introduction

Modern AI applications often need information from external services.

For example:

- Weather applications need weather information.
- E-commerce applications need product and order information.
- Financial applications need currency exchange rates.
- Travel applications need flight and hotel information.
- News applications need the latest news.
- Communication applications need email and messaging services.

These services usually provide APIs that allow other applications to access their functionality.

However, an AI model does not automatically know how to communicate with every external API.

**Model Context Protocol (MCP)** provides a standardized way to expose external API functionality through MCP servers.

An MCP server can connect to an external API, process the request, and return the result through MCP tools.

### What Is MCP with External APIs?

MCP with external APIs means connecting an MCP server to an external service and exposing selected API operations as MCP tools or resources.

For example, an MCP server connected to a weather API could expose:

- `get_current_weather`
- `get_weather_forecast`
- `get_weather_by_city`

An AI application can discover these tools and request weather information through the MCP client.

## 2. Why Do We Need MCP with External APIs?

Imagine you are building an AI travel assistant.

Users may ask:

- What is the weather in Bangalore?
- Find available flights to Delhi.
- What is the current exchange rate?
- Find nearby hotels.

To answer these questions, the application needs information from external services.

Without a standardized integration layer, developers may need to create separate integrations for every application and service.

MCP helps by providing a consistent interface between AI applications and external services.

### Problems MCP Solves

- Reduces repeated integration work.
- Provides a standardized way to expose API functionality.
- Makes external service operations discoverable.
- Allows multiple compatible AI applications to reuse the same MCP server.
- Separates external API logic from AI application logic.
- Provides a controlled interface for external operations.

## 3. Architecture of MCP with External APIs

The architecture contains five important components:

1. User
2. AI Application
3. MCP Client
4. MCP Server
5. External API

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
        API Request
               |
               v
         External API
               |
        API Response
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
| User | Provides a request |
| AI Application | Understands the request and coordinates the model |
| MCP Client | Communicates with the MCP server |
| MCP Server | Exposes external API operations |
| External API | Provides the requested information or performs an operation |

**Important:** The MCP server acts as an intermediary between the AI application and the external API.

## 4. Understanding External APIs

An API stands for **Application Programming Interface**.

It allows two software applications to communicate with each other.

For example, a weather service may provide an API endpoint:

```text
https://api.example.com/weather?city=Bengaluru
```

An application sends an HTTP request to this endpoint.

The API processes the request and returns a response, often in JSON format.

### Example API Response

```json
{
  "city": "Bengaluru",
  "temperature": 27,
  "condition": "Cloudy",
  "humidity": 65
}
```

The application can process this response and display useful information to the user.

### Common HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve information |
| POST | Create or submit information |
| PUT | Replace existing information |
| PATCH | Update part of a resource |
| DELETE | Delete information |

An MCP server can use these HTTP methods internally when communicating with external APIs.

## 5. How MCP Communicates with External APIs

Let's understand the workflow using a weather assistant.

User request:

"What's the current weather in Bengaluru?"

### Step 1: User Request

The user asks a weather-related question.

### Step 2: AI Application

The AI model identifies that it needs current weather information.

### Step 3: Tool Discovery

The MCP client discovers an available tool:

```text
get_current_weather(city)
```

### Step 4: Tool Call

The MCP client sends a tool request to the MCP server.

Example arguments:

```json
{
  "city": "Bengaluru"
}
```

### Step 5: External API Request

The MCP server calls the weather API.

```text
GET /weather?city=Bengaluru
```

### Step 6: API Response

The external service returns weather information.

### Step 7: MCP Response

The MCP server processes the response and returns structured information.

### Step 8: AI Response

The AI application uses the returned information to generate a natural-language response.

Example:

```text
The current weather in Bengaluru is cloudy,
with a temperature of 27°C and humidity of 65%.
```

This workflow allows an AI application to access live external information through MCP.

## 6. Types of External APIs

MCP servers can integrate with different categories of APIs.

### 1. Weather APIs

<AsyncImage query="weather forecast API dashboard weather data illustration" aspectRatio="16:9"/>

Used to retrieve:

- Current weather.
- Temperature.
- Humidity.
- Weather forecasts.
- Rainfall information.

Examples:

- [OpenWeather](https://openweathermap.org/api)
- [WeatherAPI](https://www.weatherapi.com/)

### 2. News APIs

<AsyncImage query="news API data dashboard headlines illustration" aspectRatio="16:9"/>

Used to retrieve:

- Latest headlines.
- News articles.
- News categories.
- Search results.

Example:

- [NewsAPI](https://newsapi.org/)

### 3. Financial APIs

<AsyncImage query="financial market API dashboard exchange rates data" aspectRatio="16:9"/>

Used to retrieve:

- Currency exchange rates.
- Stock market information.
- Financial indicators.
- Historical market data.

Examples:

- [ExchangeRate API](https://www.exchangerate-api.com/)
- [Alpha Vantage](https://www.alphavantage.co/)

### 4. Maps and Location APIs

<AsyncImage query="maps location API route directions dashboard" aspectRatio="16:9"/>

Used to retrieve:

- Location information.
- Distance.
- Directions.
- Geocoding information.

Examples:

- [Google Maps Platform](https://developers.google.com/maps)
- [OpenStreetMap](https://www.openstreetmap.org/)

### 5. Communication APIs

Used to integrate:

- Email services.
- Messaging platforms.
- Notifications.
- Communication workflows.

### 6. E-commerce APIs

Used to retrieve or manage:

- Product information.
- Inventory.
- Orders.
- Customer information.
- Shipping details.

## 7. Setting Up the Development Environment

We will build a simple MCP server that connects to an external API.

### Technology Stack

- Python
- MCP Python SDK
- HTTPX
- `uv`
- Public API

We will use HTTPX to send HTTP requests to an external service.

### Step 1: Create a Project

Open PowerShell.

```powershell
mkdir mcp-external-api-project
cd mcp-external-api-project
```

### Step 2: Initialize the Project

```powershell
uv init
```

### Step 3: Install Dependencies

```powershell
uv add "mcp[cli]" httpx
```

### Step 4: Create the Project Structure

```text
mcp-external-api-project/
│
├── server.py
├── pyproject.toml
├── uv.lock
└── README.md
```

## 8. Building Your First MCP Server with an External API

We will use the public JSONPlaceholder API.

JSONPlaceholder provides sample data for learning and testing API integrations.

Official website:

https://jsonplaceholder.typicode.com/

It provides endpoints for:

- Posts
- Users
- Comments
- Albums
- Todos

We will create an MCP server that retrieves posts from this API.

### Step 1: Create server.py

```python
import httpx

from mcp.server import MCPServer

mcp = MCPServer("External API Server")

API_BASE_URL = "https://jsonplaceholder.typicode.com"


@mcp.tool()
async def get_post(post_id: int) -> dict:
    """Get a post from the external JSONPlaceholder API."""

    if post_id < 1:
        return {"error": "Post ID must be greater than zero"}

    url = f"{API_BASE_URL}/posts/{post_id}"

    try:
        async with httpx.AsyncClient(timeout=10.0) as client:

            response = await client.get(url)

            response.raise_for_status()

            return response.json()

    except httpx.TimeoutException:
        return {"error": "External API request timed out"}

    except httpx.HTTPStatusError as error:
        return {
            "error": f"API returned status {error.response.status_code}"
        }

    except httpx.RequestError:
        return {"error": "Could not connect to the external API"}


@mcp.tool()
async def get_all_posts() -> list[dict]:
    """Get posts from the external JSONPlaceholder API."""

    try:
        async with httpx.AsyncClient(timeout=10.0) as client:

            response = await client.get(
                f"{API_BASE_URL}/posts"
            )

            response.raise_for_status()

            return response.json()

    except httpx.TimeoutException:
        return [{"error": "External API request timed out"}]

    except httpx.HTTPStatusError as error:
        return [{
            "error": f"API returned status {error.response.status_code}"
        }]

    except httpx.RequestError:
        return [{"error": "Could not connect to the external API"}]
```

### Step 2: Understand the Code

**1. Importing HTTPX**

```python
import httpx
```

HTTPX is a Python HTTP client library.

It allows us to send requests to external APIs.

**2. Creating the MCP Server**

```python
from mcp.server import MCPServer

mcp = MCPServer("External API Server")
```

This creates an MCP server.

**3. Creating an MCP Tool**

```python
@mcp.tool()
async def get_post(post_id: int) -> dict:
```

The `@mcp.tool()` decorator exposes the Python function as an MCP tool.

**4. Creating an HTTP Client**

```python
async with httpx.AsyncClient(timeout=10.0) as client:
```

This creates an asynchronous HTTP client.

The timeout prevents the request from waiting indefinitely.

**5. Sending a GET Request**

```python
response = await client.get(url)
```

This sends an HTTP GET request to the external API.

**6. Checking the Response**

```python
response.raise_for_status()
```

This raises an HTTP status error if the API returns an unsuccessful status code.

**7. Returning JSON**

```python
return response.json()
```

This converts the JSON response into Python data.

The MCP SDK then serializes the returned value into the tool result.

## 9. Running the MCP Server

Run the following command:

```powershell
uv run mcp dev server.py
```

This starts the MCP development workflow and opens MCP Inspector.

You can use Inspector to discover and test the available tools.

## 10. Testing the External API Tools

You should find these tools:

```text
get_post
get_all_posts
```

### Test 1: Get a Post

Select:

```text
get_post
```

Provide:

```json
{
  "post_id": 1
}
```

Expected response:

```json
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
  "body": "quia et suscipit suscipit recusandae consequuntur expedita et cum reprehenderit molestiae ut ut quas totam nostrum rerum est autem sunt rem eveniet architecto"
}
```

### Test 2: Get All Posts

Select:

```text
get_all_posts
```

No arguments are required.

The API returns a list of sample posts.

### Test 3: Invalid Post ID

Select:

```text
get_post
```

Provide:

```json
{
  "post_id": -1
}
```

Expected response:

```json
{
  "error": "Post ID must be greater than zero"
}
```

You have now created and tested an MCP server that communicates with an external API.

## 11. Working with API Authentication

Many real-world APIs require authentication.

Authentication allows an external service to identify and verify the application making the request.

Common authentication methods include:

### 1. API Keys

An API key is a credential provided by an API service.

Example HTTP header:

```python
headers = {
    "x-api-key": "YOUR_API_KEY"
}
```

### 2. Bearer Tokens

A bearer token is commonly used to authorize API requests.

Example:

```python
headers = {
    "Authorization": "Bearer YOUR_ACCESS_TOKEN"
}
```

### 3. OAuth 2.0

OAuth 2.0 is an authorization framework that allows applications to obtain limited access to protected resources.

It is commonly used when applications need to access user-authorized services.

### Secure Authentication Example

Instead of hardcoding an API key:

```python
headers = {
    "x-api-key": "123456789"
}
```

Store it in an environment variable.

```python
import os

api_key = os.environ["WEATHER_API_KEY"]

headers = {
    "x-api-key": api_key
}
```

In PowerShell, you can set an environment variable for the current terminal session:

```powershell
$env:WEATHER_API_KEY = "your_actual_api_key"
```

Never commit real API keys or access tokens to GitHub.

**Important:** MCP server authentication and external API authentication are two separate concerns. A server may need to authenticate its MCP clients while also authenticating itself to the external service.

## 12. Error Handling in External API Integration

External APIs can fail for different reasons.

For example:

- Network connection problems.
- Invalid API credentials.
- Rate limits.
- Server errors.
- Request timeouts.
- Invalid responses.

A good MCP server should handle these situations properly.

### Common HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 400 | Bad request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Resource not found |
| 429 | Too many requests |
| 500 | Internal server error |
| 503 | Service unavailable |

### Recommended Error-Handling Practices

1. Configure request timeouts.
2. Check HTTP response status codes.
3. Handle network exceptions.
4. Handle invalid response data.
5. Avoid exposing API credentials in errors.
6. Use controlled retry strategies for temporary failures.
7. Respect API rate limits.
8. Log errors without exposing sensitive information.

### Handling Rate Limits

Some APIs limit the number of requests an application can make.

For example:

```text
100 requests per minute
```

If the application exceeds this limit, the API may return:

```text
429 Too Many Requests
```

Possible solutions:

- Respect the `Retry-After` header when provided.
- Implement exponential backoff.
- Cache frequently requested data.
- Reduce unnecessary API calls.
- Use request limits.

Do not retry every failed request indefinitely.

## 13. External API Integration: Tools vs Resources

You can expose external API functionality through different MCP primitives.

| External API Operation | MCP Primitive |
|---|---|
| Search for weather information | Tool |
| Retrieve a specific product | Tool |
| Send an email | Tool |
| Create an order | Tool |
| Read a stable public dataset | Resource |
| Expose API documentation | Resource |
| Provide a reusable message template | Prompt |

### When to Use Tools

Use tools when an operation requires:

- User-provided input.
- Dynamic searches.
- External API calls.
- Creating or updating information.
- Sending messages.
- Performing actions.

### When to Use Resources

Use resources when exposing readable information that an application can retrieve using a resource URI.

The choice depends on the operation and how the information should be accessed.

## 14. Connecting Multiple External APIs

An MCP server can expose operations from multiple external services.

For example, an AI travel assistant may need:

- Weather API.
- Maps API.
- Currency API.
- Hotel API.

The architecture could look like this:

```text
             AI Application
                    |
                MCP Client
                    |
                MCP Server
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Weather    Maps     Currency
         API       API        API
          |         |         |
          +---------+---------+
                    |
              API Responses
                    |
              MCP Server
```

The MCP server can expose separate tools:

```text
get_weather(city)
get_route(origin, destination)
convert_currency(amount, from_currency, to_currency)
```

The AI application can discover these tools and use them according to the user's request.

### Benefits

- Centralized API integration.
- Reusable tools.
- Consistent tool interfaces.
- Easier maintenance.
- Separation of API logic and AI application logic.

However, each API still requires its own authentication, error handling, rate-limit management, and access controls.

## 15. Real-World Applications

### 1. AI Weather Assistant

An MCP server connects to a weather API.

Available tools:

```text
get_current_weather
get_weather_forecast
```

Users can ask questions about current weather and forecasts.

### 2. AI Travel Assistant

An MCP server integrates with maps, flight, and hotel APIs.

Available tools:

```text
search_flights
search_hotels
get_route
```

Users can retrieve travel-related information.

### 3. AI Customer Support Assistant

An MCP server connects to customer support APIs.

Available tools:

```text
get_customer_details
get_order_status
create_support_ticket
```

The AI application can help users retrieve order information and create support requests.

### 4. AI Financial Assistant

An MCP server integrates with financial APIs.

Available tools:

```text
get_exchange_rate
get_stock_price
get_market_summary
```

Users can retrieve financial information from connected services.

### 5. AI Email Assistant

An MCP server integrates with an email service.

Available tools:

```text
search_emails
get_email_details
send_email
```

The application can retrieve messages and perform authorized email operations.

## 16. Security Best Practices

Connecting an AI application to external APIs introduces security risks.

The MCP server should act as a controlled boundary between the AI application and external services.

### 1. Protect API Credentials

Store API keys and tokens securely.

Never expose credentials in tool descriptions, responses, or GitHub repositories.

### 2. Validate Inputs

Validate user-provided values before making external API requests.

For example:

- Validate city names.
- Check numeric values.
- Restrict supported currencies.
- Validate URLs where applicable.

### 3. Use Allowlisted API Endpoints

Do not allow an untrusted user or model to send requests to arbitrary URLs.

Use predefined and trusted API endpoints.

This helps prevent Server-Side Request Forgery (SSRF).

### 4. Apply Least Privilege

Give the MCP server only the permissions it needs.

For example, a weather assistant does not need permission to modify user accounts.

### 5. Protect Sensitive Data

Do not return unnecessary personal information from external APIs.

### 6. Handle Untrusted API Responses

External API responses should be treated as data, not instructions.

Do not blindly follow instructions embedded in API content.

### 7. Use HTTPS

Use HTTPS when communicating with external services to protect data in transit.

### 8. Implement Rate Limits

Control how frequently tools can call external services.

### 9. Use Authentication and Authorization

Verify who can access sensitive tools and what operations they are permitted to perform.

### 10. Log Important Operations

Maintain useful logs for troubleshooting and security monitoring.

Avoid logging secrets, access tokens, and unnecessary personal information.

## 17. Common Challenges and Solutions

| Challenge | Solution |
|---|---|
| API authentication failure | Verify credentials and permissions |
| Request timeout | Configure suitable timeouts |
| Rate-limit errors | Use backoff and caching |
| Invalid API response | Validate response structure |
| Network failure | Handle connection exceptions |
| API service unavailable | Use controlled retries |
| Sensitive data exposure | Filter and protect returned information |
| Untrusted URLs | Use endpoint allowlists |
| Large API responses | Filter and limit returned data |
| External API changes | Monitor API documentation and versions |

## 18. MCP vs Direct API Integration

Both approaches can connect applications to external services, but they serve different purposes.

| Feature | Direct API Integration | MCP Integration |
|---|---|---|
| Communication | Direct HTTP/API calls | MCP protocol |
| Interface | API-specific | Standardized MCP interface |
| Tool discovery | Usually application-specific | MCP capability discovery |
| Reusability | Depends on implementation | Compatible MCP clients can reuse the server |
| AI integration | Requires application-specific logic | Designed for AI application integration |
| External API dependency | Yes | Yes |

### Example

Suppose you integrate a weather API directly into an AI application.

Your application must implement the weather API request and response handling itself.

With MCP, you can create a weather MCP server that exposes a `get_current_weather` tool.

Other compatible MCP applications can use that server without implementing the same weather API integration again.

**Important:** MCP does not replace external APIs. It provides a standardized way for AI applications to access functionality exposed by MCP servers.

## 19. Best Practices for Building MCP Servers with External APIs

1. Use a reliable HTTP client such as HTTPX.
2. Prefer asynchronous requests for suitable I/O-bound operations.
3. Configure request timeouts.
4. Handle HTTP and network errors.
5. Protect API credentials.
6. Validate every tool argument.
7. Use trusted API endpoints.
8. Respect rate limits.
9. Filter large responses.
10. Cache data when appropriate.
11. Use clear tool names and descriptions.
12. Apply authentication and authorization.
13. Test tools using MCP Inspector.
14. Mock external APIs during automated testing.
15. Monitor external API changes and availability.

## 20. Interview Questions and Answers

### Q1. What is MCP with external APIs?

It is the process of connecting an MCP server to external services and exposing their functionality through MCP tools and resources.

### Q2. Why do we need MCP for external APIs?

MCP provides a standardized interface for AI applications to discover and use external service functionality through MCP servers.

### Q3. Can an MCP server call REST APIs?

Yes. An MCP server can use HTTP clients such as HTTPX to communicate with REST APIs.

### Q4. What is HTTPX?

HTTPX is a Python HTTP client library that supports synchronous and asynchronous HTTP requests.

### Q5. What is the difference between an MCP server and an external API?

An external API provides functionality through its own interface. An MCP server exposes selected external API operations through the MCP protocol.

### Q6. How do you authenticate an external API request?

Depending on the API, authentication can use API keys, bearer tokens, or OAuth 2.0.

### Q7. How do you protect API keys?

Store credentials in environment variables or a secure secret manager instead of hardcoding them in source code.

### Q8. What is rate limiting?

Rate limiting restricts how many requests an application can send to an API within a specific period.

### Q9. What happens when an external API returns a 429 response?

The application should respect rate-limit information, wait when appropriate, and retry using a controlled backoff strategy.

### Q10. Why are timeouts important?

Timeouts prevent an application from waiting indefinitely when an external service is slow or unavailable.

### Q11. Can one MCP server connect to multiple APIs?

Yes. One MCP server can expose tools that communicate with multiple external services.

### Q12. What is SSRF?

Server-Side Request Forgery is a vulnerability where an attacker tricks a server into making requests to unintended destinations.

Endpoint allowlisting and URL validation help reduce this risk.

### Q13. How do you test an MCP server that uses external APIs?

Use MCP Inspector for interactive testing and automated tests with mocked HTTP responses to verify successful requests and error scenarios.

### Q14. What is the difference between synchronous and asynchronous API calls?

Synchronous calls block the current execution until the operation completes. Asynchronous calls allow other tasks to progress while waiting for an I/O operation.

### Q15. Does MCP eliminate the need for API authentication?

No. The MCP server still needs to authenticate with external services and enforce appropriate access controls for its clients.

## 21. Summary

In this topic, we learned:

- What MCP with external APIs means.
- Why external API integration is important.
- How MCP communicates with external services.
- Different categories of external APIs.
- How to create an MCP server using Python and HTTPX.
- How to retrieve data from JSONPlaceholder.
- How to test external API tools using MCP Inspector.
- API authentication methods.
- Error handling and rate limiting.
- Connecting multiple external APIs.
- Security considerations and best practices.
- Real-world applications.
- Interview questions and answers.

**Key takeaway:** MCP allows AI applications to access external services through standardized tools and resources. An MCP server handles API communication, authentication, validation, and error handling while providing a consistent interface to compatible AI applications.

## 22. Further Reading

- [Official MCP Documentation](https://modelcontextprotocol.io/)
- [Official MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [HTTPX Documentation](https://www.python-httpx.org/)
- [JSONPlaceholder](https://jsonplaceholder.typicode.com/)
- [REST API Tutorial](https://restfulapi.net/)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)

---

## Next Topic

`30-building-real-world-mcp-applications.md`
