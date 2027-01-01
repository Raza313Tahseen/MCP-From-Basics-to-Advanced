# MCP Authentication and Authorization

## 1. Introduction

Authentication and authorization are important security concepts in Model Context Protocol (MCP).

When an MCP client connects to a protected MCP server, the server may need to verify the user's identity and check whether the user has permission to perform the requested operation.

For example, imagine an MCP server connected to a company's employee database.

- An employee can view their own profile.
- A manager can view their team's information.
- An administrator can manage employee records.

The server must identify the requester and enforce the correct permissions.

MCP supports an authorization framework for HTTP-based transports, commonly using OAuth 2.1.

## 2. What Is Authentication?

**Authentication is the process of verifying who a user or application is.**

It answers:

> Who are you?

For example:

1. A user opens an AI application.
2. The application asks the user to sign in.
3. The user enters their credentials or signs in through an identity provider.
4. The identity provider verifies the user.
5. The user receives an authenticated session.

Authentication establishes an identity, but it does not automatically grant permission to access every resource.

### Example

Suppose a user signs in to an MCP-powered banking application.

The system verifies that the user is:

```text
User: tahseen@example.com
Authentication Status: Verified
```

The user is authenticated, but the server must still determine which banking operations are permitted.

## 3. What Is Authorization?

**Authorization is the process of deciding what an authenticated user or application is allowed to access or perform.**

It answers:

> What are you allowed to do?

For example:

| User role | Allowed operations |
|---|---|
| Employee | View own profile |
| Manager | View team information |
| Administrator | Manage employee records |

Authorization is checked whenever a protected operation is requested.

### Example

An authenticated employee requests access to the employee database.

The server checks whether the employee has permission to view the requested record.

```text
User: employee@example.com
Requested Action: Delete Employee Record
Permission: Denied
```

The user is authenticated, but the requested operation is not authorized.

## 4. Authentication vs Authorization

These concepts work together but have different responsibilities.

| Authentication | Authorization |
|---|---|
| Verifies identity | Checks permissions |
| Answers who you are | Answers what you can do |
| Happens before access decisions | Happens when access is requested |
| Uses credentials, identity providers, or tokens | Uses roles, scopes, policies, and permissions |
| Example: User signs in | Example: User can read a file |

**Remember:**

- Authentication verifies identity.
- Authorization controls access.
- A user can be authenticated but not authorized to perform a particular action.

## 5. Why Does MCP Need Authentication and Authorization?

MCP servers can expose tools, resources, and prompts that interact with external systems.

Some operations may involve sensitive information or important actions.

Examples include:

- Reading private files.
- Accessing customer information.
- Querying company databases.
- Sending emails.
- Updating records.
- Accessing financial information.
- Calling external APIs.

Without proper access controls, an unauthorized user could access sensitive data or execute operations they should not be allowed to perform.

Authentication and authorization help protect these operations.

### Example

Consider an MCP server with these tools:

```text
get_customer_details
update_customer_details
delete_customer_account
```

Different users may have different permissions.

```text
Support Agent:
- Read customer details
- Update customer details

Administrator:
- Read customer details
- Update customer details
- Delete customer account
```

The server must enforce these permissions instead of trusting the AI model or the client application to follow them.

## 6. Main Components of MCP Authorization

MCP authorization commonly involves three important parties.

### 1. MCP Client

The MCP client connects to the MCP server and makes requests on behalf of a user or application.

Its responsibilities include:

- Discovering the server's authorization requirements.
- Obtaining an appropriate access token.
- Sending the token with protected HTTP requests.
- Handling authorization challenges.

### 2. MCP Server

The MCP server exposes tools, resources, and prompts.

When authorization is required, it acts as an OAuth resource server.

Its responsibilities include:

- Protecting its endpoints.
- Validating access tokens.
- Checking token audience and expiration.
- Enforcing permissions and required scopes.
- Rejecting unauthorized requests.

### 3. Authorization Server

The authorization server verifies the user or application and issues access tokens.

Examples include identity and authorization platforms such as:

- Keycloak
- Auth0
- Microsoft Entra ID
- Other OAuth-compatible authorization servers

Its responsibilities include:

- Authenticating users when required.
- Obtaining user consent when required.
- Issuing access tokens.
- Managing token expiration and refresh.
- Applying authorization policies.

### Architecture

```text
             User
               |
               v
          MCP Client
               |
               | Authorization required
               v
       Authorization Server
               |
               | Access Token
               v
          MCP Client
               |
               | Bearer Token
               v
           MCP Server
               |
               | Validate Token
               | Check Permissions
               v
        Protected MCP Tools
               |
               v
         Requested Result
```

The authorization server issues tokens, while the MCP server validates tokens presented to its protected endpoints.

## 7. What Is OAuth 2.1?

OAuth 2.1 is an authorization framework that allows an application to access protected resources with permission.

Instead of sharing a user's password with every application, OAuth uses access tokens.

For example:

A user wants an AI application to access files stored in a cloud service.

The application redirects the user through an authorization process. After the user grants permission, the authorization server issues an access token.

The application uses that token to request permitted operations from the protected service.

### Important OAuth Terms

| Term | Meaning |
|---|---|
| Resource Owner | The user or entity that owns the protected data |
| Client | The application requesting access |
| Authorization Server | The system that authenticates and issues tokens |
| Resource Server | The server that protects the requested data or operations |
| Access Token | A credential used to access protected resources |
| Refresh Token | A credential used to obtain a new access token |
| Scope | A description of the permissions requested or granted |

In MCP authorization:

- The MCP client acts as the OAuth client.
- The MCP server acts as the resource server.
- The authorization server issues the access token.
- The user may act as the resource owner.

## 8. How OAuth Authorization Works in MCP

For an HTTP-based MCP server, the authorization process generally follows these steps.

### Step 1: Client Connects to the MCP Server

The MCP client sends a request to a protected MCP endpoint.

The request does not contain a valid access token.

### Step 2: Server Requests Authorization

The server responds with an HTTP `401 Unauthorized` response.

It can include a `WWW-Authenticate` header that identifies the protected resource metadata location.

### Step 3: Client Discovers Authorization Information

The client retrieves the MCP server's OAuth Protected Resource Metadata.

This metadata identifies the authorization server or servers associated with the protected MCP resource.

The client then discovers the authorization server's supported endpoints and capabilities.

### Step 4: Client Obtains Authorization

The client obtains a client identity using a supported registration mechanism.

It then starts the OAuth authorization flow.

For user-based authorization, the user may be redirected to sign in and approve the requested permissions.

The authorization flow commonly uses:

- Authorization Code Flow
- PKCE
- State validation
- Resource indicators

### Step 5: Authorization Server Issues an Access Token

After successful authorization, the client obtains an access token intended for the MCP server.

The token may contain information such as:

```json
{
  "sub": "user-123",
  "aud": "https://mcp.example.com",
  "scope": "files:read",
  "exp": 1893456000
}
```

This is an illustrative token claim structure. Actual token formats and claims depend on the authorization server.

### Step 6: Client Sends the Access Token

The client includes the token in the HTTP Authorization header.

```http
Authorization: Bearer <access-token>
```

The access token should not be placed in the URL query string.

### Step 7: MCP Server Validates the Token

The server verifies that the token:

- Was issued by a trusted authorization server.
- Is valid and has not expired.
- Is intended for this MCP server.
- Has the required permissions.
- Meets the server's authorization policies.

### Step 8: Server Processes the Request

If authorization succeeds, the MCP server processes the requested operation.

Otherwise, it rejects the request.

### Flow Diagram

```text
MCP Client
    |
    | 1. Request protected resource
    v
MCP Server
    |
    | 2. 401 Unauthorized
    v
MCP Client
    |
    | 3. Discover authorization metadata
    v
Authorization Server
    |
    | 4. Authenticate and authorize user
    v
User
    |
    | 5. Approves requested permissions
    v
Authorization Server
    |
    | 6. Issues access token
    v
MCP Client
    |
    | 7. Sends bearer token
    v
MCP Server
    |
    | 8. Validates token and permissions
    v
Protected MCP Operation
```

## 9. What Is an Access Token?

An access token is a credential that allows a client to access a protected resource.

In MCP, the client sends an appropriate access token when making requests to a protected HTTP-based MCP server.

Example:

```http
POST /mcp HTTP/1.1
Host: mcp.example.com
Authorization: Bearer ACCESS_TOKEN
Content-Type: application/json
```

The MCP server validates the token before allowing access.

### Important Access Token Properties

- It should have a limited lifetime.
- It should be issued for the intended resource.
- It should carry or represent appropriate permissions.
- It should be protected during storage and transmission.
- It should never be exposed in application logs or public code.

**Important:** A token issued for one API must not automatically be accepted by another API or MCP server.

## 10. What Is a Refresh Token?

A refresh token is a credential that can be used to obtain a new access token without requiring the user to complete the entire authorization process again.

For example:

```text
Access Token:
Valid for a limited period.

Access Token Expires
        |
        v
Client Uses Refresh Token
        |
        v
Authorization Server
        |
        v
New Access Token
```

Refresh tokens are generally longer-lived and require stronger protection than ordinary access tokens.

Best practices:

- Store refresh tokens securely.
- Never expose them to an LLM.
- Do not place them in URLs.
- Follow the authorization server's rotation and revocation rules.
- Do not assume every authorization server will issue refresh tokens.

## 11. What Are OAuth Scopes?

A scope describes the level of access requested or granted to a client.

Scopes help define what operations an access token can authorize.

For example:

```text
files:read
files:write
users:read
users:delete
```

These scopes have illustrative meanings:

| Scope | Permission |
|---|---|
| `files:read` | Read files |
| `files:write` | Create or update files |
| `users:read` | View user information |
| `users:delete` | Delete user records |

### Example

Suppose an MCP server provides two tools:

```text
read_file
delete_file
```

The server requires:

```text
read_file:
    files:read

delete_file:
    files:delete
```

A token containing only:

```text
files:read
```

should not be allowed to delete files.

### Why Are Scopes Important?

Scopes support the principle of least privilege.

Instead of granting every permission, the application requests only the permissions needed for its intended operations.

## 12. Authentication and Authorization in STDIO vs HTTP

MCP supports different transport mechanisms, and the authorization approach depends on the transport.

### HTTP-Based Transport

For HTTP-based MCP transports, the MCP authorization specification defines an OAuth-based authorization framework.

Typical responsibilities include:

- Authorization server discovery.
- Access token acquisition.
- Bearer token transmission.
- Token validation.
- Scope and permission enforcement.

Example:

```http
Authorization: Bearer <access-token>
```

### STDIO Transport

For STDIO-based MCP servers, the MCP authorization specification recommends that implementations should not use the HTTP OAuth authorization flow.

Instead, credentials are generally obtained through environment variables or other secure host and operating-system mechanisms.

Example:

```python
import os

api_key = os.getenv("EXTERNAL_API_KEY")

if not api_key:
    raise RuntimeError("API key is missing")
```

The application should securely provide the required environment variable to the server process.

### Comparison

| HTTP Transport | STDIO Transport |
|---|---|
| Commonly uses OAuth authorization | Commonly uses host or environment credentials |
| Uses HTTP bearer tokens | Uses credentials supplied to the process |
| Supports HTTP authorization challenges | Does not use the HTTP authorization challenge flow |
| Suitable for remote protected servers | Commonly used for local server processes |

**Important:** STDIO does not automatically make a server secure. Local processes still require appropriate permissions, credential protection, and isolation.

## 13. Role-Based Access Control (RBAC)

Role-Based Access Control is an authorization approach in which permissions are assigned to roles.

Users receive roles, and roles determine which operations they can perform.

### Example

Consider a customer support MCP server.

```text
Roles:

ADMIN
SUPPORT_AGENT
CUSTOMER
```

Permissions:

| Role | Read Customer | Update Customer | Delete Customer |
|---|---|---|---|
| Admin | Yes | Yes | Yes |
| Support Agent | Yes | Yes | No |
| Customer | Own data only | Own data only | No |

### How It Works

```text
User
 |
 v
Assigned Role
 |
 v
Role Permissions
 |
 v
Requested Operation
 |
 v
Allow or Deny
```

RBAC makes it easier to manage permissions for applications with many users.

## 14. Attribute-Based Access Control (ABAC)

Attribute-Based Access Control makes authorization decisions using attributes associated with the user, resource, action, and environment.

For example, access may depend on:

- User department.
- User location.
- Resource ownership.
- Requested operation.
- Time of request.
- Data sensitivity.

### Example

A company employee can access a document only when:

```text
User Department = Finance
Document Department = Finance
User Status = Active
```

If these conditions are satisfied, access may be allowed.

Otherwise, the request is denied.

### RBAC vs ABAC

| RBAC | ABAC |
|---|---|
| Uses roles | Uses attributes and policies |
| Easier to implement | More flexible |
| Suitable for role-based permissions | Suitable for context-dependent permissions |
| Example: Admin can delete records | Example: Finance employee can access finance documents |

Applications can combine RBAC and ABAC when necessary.

## 15. How to Secure MCP Tools with Permissions

An MCP server should enforce authorization on the server side.

Do not depend only on the AI model, prompt instructions, or client interface to restrict access.

### Example

Suppose an MCP server exposes these tools:

```text
get_customer
update_customer
delete_customer
```

The application may define these policies:

```python
TOOL_PERMISSIONS = {
    "get_customer": ["customer:read"],
    "update_customer": ["customer:write"],
    "delete_customer": ["customer:delete"]
}
```

An illustrative authorization check:

```python
def check_permission(user_scopes, required_scope):
    return required_scope in user_scopes


def authorize_tool(tool_name, user_scopes):
    required_scope = {
        "get_customer": "customer:read",
        "update_customer": "customer:write",
        "delete_customer": "customer:delete"
    }

    scope = required_scope.get(tool_name)

    if scope is None:
        raise PermissionError("Unknown or restricted tool")

    if not check_permission(user_scopes, scope):
        raise PermissionError("Access denied")

    return True
```

Usage:

```python
user_scopes = ["customer:read", "customer:write"]

authorize_tool("get_customer", user_scopes)
```

The check succeeds because the user has the required scope.

However:

```python
authorize_tool("delete_customer", user_scopes)
```

The check fails because the user does not have `customer:delete`.

This is a simplified authorization example, not a complete OAuth token verifier. In a real MCP server, the scopes must come from a validated access token or trusted authorization context.

## 16. Token Validation in an MCP Server

An MCP server must not trust a token just because it exists.

The server needs to validate the token before processing protected requests.

Important validation checks include:

### 1. Signature or Token Introspection

For a signed JWT, verify its signature using trusted keys and the expected algorithm.

For opaque tokens, use an appropriate trusted introspection mechanism.

### 2. Issuer

Verify that the token was issued by an expected authorization server.

### 3. Audience

Verify that the token was issued specifically for the MCP server.

For example:

```text
Expected Audience:
https://mcp.example.com

Token Audience:
https://mcp.example.com
```

The audience must match the intended resource according to the server's validation rules.

### 4. Expiration

Verify that the token has not expired.

### 5. Scopes and Permissions

Check whether the token contains the permissions needed for the requested operation.

### 6. Additional Policy Checks

Depending on the application, also verify:

- Account status.
- User or tenant restrictions.
- Resource ownership.
- Required authentication strength.
- Whether the operation requires additional approval.

**Important:** A valid token does not automatically mean every operation is permitted.

## 17. Resource Indicators and Token Audience

A resource indicator identifies the protected resource for which a client is requesting an access token.

This helps prevent a token intended for one service from being used against another service.

For example:

```text
MCP Server:
https://mcp.example.com

External API:
https://api.example.com
```

A token intended for the MCP server should not automatically be accepted by the external API.

The MCP authorization specification requires clients to identify the target MCP resource through the OAuth `resource` parameter in authorization and token requests.

The server must validate that the access token was issued specifically for that MCP resource.

### Why Is This Important?

Without proper audience validation, an attacker may attempt to reuse a token against an unintended service.

Resource indicators and audience validation help prevent this type of token misuse.

## 18. Important OAuth Security Mechanisms

Several mechanisms help protect the authorization flow.

### 1. PKCE

PKCE stands for Proof Key for Code Exchange.

It protects the OAuth Authorization Code Flow against authorization code interception.

The client creates a random code verifier and derives a code challenge from it.

```text
Code Verifier
     |
     v
Code Challenge
     |
     v
Authorization Request
     |
     v
Authorization Code
     |
     v
Token Request + Code Verifier
     |
     v
Access Token
```

The authorization server checks that the verifier matches the original challenge.

### 2. State Parameter

The OAuth `state` parameter helps protect the authorization flow against CSRF attacks and associates the authorization response with the request that initiated it.

A client should generate an unpredictable state value, store it securely for the pending authorization request, and validate the returned value.

State is not proof of a user's identity.

### 3. Redirect URI Validation

The authorization server must validate redirect URIs to prevent authorization codes or responses from being sent to an attacker-controlled destination.

Use exact redirect URI matching according to the applicable OAuth requirements.

### 4. HTTPS

HTTP-based authorization flows should use secure HTTPS connections.

This protects tokens and authorization data while they travel between systems.

### 5. Short-Lived Tokens

Short-lived access tokens reduce the period during which a stolen token can be misused.

### 6. Secure Token Storage

Store tokens in secure storage appropriate to the environment.

Examples include:

- Operating-system credential stores.
- Secure application storage.
- Protected server-side secret stores.

Do not hardcode tokens in source code or commit them to GitHub.

## 19. Token Passthrough: What Should You Avoid?

Token passthrough means forwarding a token received for one service to another service without obtaining a token specifically intended for that destination.

This is unsafe.

### Incorrect Approach

```text
MCP Client
    |
    | Token issued for MCP Server
    v
MCP Server
    |
    | Forwards the same token
    v
External API
```

The external API may receive a credential that was never intended for it.

### Better Approach

```text
MCP Client
    |
    | MCP-specific access token
    v
MCP Server
    |
    | Validates MCP token
    |
    | Obtains an appropriate credential
    v
External API
```

If the MCP server needs to access another protected service, it should use a credential or delegated authorization mechanism specifically intended for that service.

**Important:** The MCP authorization specification prohibits token passthrough. An MCP server must not accept or forward arbitrary tokens as if they were valid credentials for its own resource.

## 20. Per-User Authorization

In applications serving multiple users, authorization must be enforced separately for each user.

Consider a customer support MCP server.

```text
User A
   |
   v
MCP Client
   |
   v
MCP Server
   |
   v
Customer Database
```

User A should not be able to access User B's private records unless the authorization policy explicitly permits it.

### Example

Suppose a request contains:

```json
{
  "customer_id": "customer-200"
}
```

The server must not assume that the requester owns this customer record.

Instead, it should:

1. Identify the authenticated principal from trusted authentication context.
2. Retrieve the requested record.
3. Check whether the principal is allowed to access that record.
4. Execute the operation only if the authorization policy permits it.

Never trust a caller-supplied user ID as proof of identity or ownership.

## 21. Common Authentication and Authorization Mistakes

| Mistake | Why It Is Dangerous |
|---|---|
| Trusting any access token | Tokens may be invalid or intended for another resource |
| Skipping audience validation | Tokens can be reused against unintended services |
| Giving every user administrator access | Creates excessive privileges |
| Hardcoding API keys | Exposes credentials in source code |
| Sharing refresh tokens | Allows unauthorized token renewal |
| Trusting user IDs from tool arguments | Enables unauthorized data access |
| Relying only on prompt instructions | AI models cannot enforce security boundaries |
| Sending tokens in URLs | Tokens may leak through logs or browser history |
| Forwarding tokens to external APIs | Creates token passthrough vulnerabilities |
| Skipping permission checks on individual operations | Users may access restricted tools or data |

## 22. Practical MCP Authentication Architecture

Consider an MCP application that manages company documents.

It provides three tools:

```text
search_documents
read_document
delete_document
```

The application defines these permissions:

```text
documents:search
documents:read
documents:delete
```

### Architecture

```text
                 User
                   |
                   v
               MCP Client
                   |
                   v
          Authorization Server
                   |
                   | Access Token
                   v
               MCP Client
                   |
                   | HTTP Request
                   | Bearer Token
                   v
               MCP Server
                   |
                   v
            Token Validation
                   |
                   v
          Authorization Checks
                   |
          +--------+--------+
          |        |        |
          v        v        v
        Search    Read    Delete
        Tool      Tool     Tool
          |        |        |
          +--------+--------+
                   |
                   v
             Document Store
```

### Example Permission Rules

| Tool | Required Permission |
|---|---|
| `search_documents` | `documents:search` |
| `read_document` | `documents:read` |
| `delete_document` | `documents:delete` |

A user with only `documents:read` should not be allowed to delete documents.

The MCP server must perform the checks before executing the tools.

## 23. Authentication vs Authorization vs Access Control

These terms are related but not identical.

| Concept | Purpose | Example |
|---|---|---|
| Authentication | Verify identity | Sign in with an identity provider |
| Authorization | Decide whether an action is allowed | Check `files:read` |
| Access Control | Enforce rules that restrict access | Prevent unauthorized file deletion |

Authentication establishes who is making a request. Authorization decides what that requester can do. Access control is the broader mechanism used to enforce those decisions.

## 24. Best Practices

Follow these practices when building secure MCP applications:

1. Use a trusted authorization server.
2. Follow the current MCP authorization specification for HTTP-based transports.
3. Validate every access token before accepting protected requests.
4. Check the token issuer, audience, expiration, and required permissions.
5. Use the principle of least privilege.
6. Request only the OAuth scopes required for the intended operations.
7. Use PKCE and validate OAuth state.
8. Validate redirect URIs.
9. Use HTTPS for remote authorization flows.
10. Store access and refresh tokens securely.
11. Never expose tokens to an LLM or include them in tool outputs.
12. Do not accept arbitrary tokens or implement token passthrough.
13. Enforce authorization on the MCP server, not just in the client.
14. Check resource ownership for user-specific data.
15. Use short-lived access tokens and appropriate refresh-token protections.
16. Log security events without logging secrets or full access tokens.
17. Review permissions whenever tools or resources are added or modified.

## 25. Interview Questions and Answers

### Q1. What is authentication?

Authentication is the process of verifying the identity of a user or application.

### Q2. What is authorization?

Authorization determines what an authenticated user or application is allowed to access or perform.

### Q3. What is the difference between authentication and authorization?

Authentication verifies identity, while authorization checks permissions.

### Q4. Why is authentication important in MCP?

MCP servers may expose sensitive tools and resources. Authentication helps ensure that requests come from an identity the system recognizes.

### Q5. Why is authorization important in MCP?

Authorization prevents users and applications from accessing resources or executing tools beyond their permitted access.

### Q6. What is OAuth 2.1?

OAuth 2.1 is an authorization framework that allows applications to access protected resources using access tokens instead of sharing user passwords.

### Q7. What are the three main parties in OAuth?

The three main parties are:

- Client
- Authorization Server
- Resource Server

The resource owner, usually the user, grants or controls access to their protected resources.

### Q8. What is an access token?

An access token is a credential that allows a client to access a protected resource within the token's permissions and validity.

### Q9. What is a refresh token?

A refresh token is used to obtain a new access token without repeating the complete user authorization process, subject to the authorization server's policies.

### Q10. What are OAuth scopes?

Scopes describe the permissions requested or granted to a client, such as reading files or updating customer records.

### Q11. What is RBAC?

Role-Based Access Control assigns permissions to roles and grants users access based on their assigned roles.

### Q12. What is ABAC?

Attribute-Based Access Control makes access decisions using attributes such as user department, resource ownership, action, and environment.

### Q13. What is PKCE?

PKCE is a security mechanism used in the OAuth Authorization Code Flow to protect authorization codes against interception.

### Q14. What is the purpose of the OAuth state parameter?

The state parameter helps protect the authorization flow against CSRF attacks and connects an authorization response to its initiating request.

### Q15. Does MCP use OAuth for STDIO transport?

The MCP authorization specification defines OAuth-based authorization for HTTP transports. STDIO implementations should instead obtain credentials through environment or host mechanisms.

### Q16. What happens when an access token expires?

The server rejects the expired token. The client may obtain a new access token using a refresh token or repeat authorization, depending on the authorization server's capabilities and policies.

### Q17. What is token audience validation?

Audience validation checks that an access token was issued for the resource server receiving it.

### Q18. Why is token passthrough dangerous?

It can expose a token to a service for which it was not issued, allowing unintended access and violating the security boundaries between services.

### Q19. Should authorization be handled only by the AI model?

No. Authorization must be enforced by the MCP server or another trusted security layer. The AI model and its prompts are not security boundaries.

### Q20. How can an MCP server prevent unauthorized tool execution?

It should validate the access token, check the required scopes and application policies, and enforce permissions before executing each protected operation.

## 26. Summary

Authentication and authorization are essential for protecting MCP servers and their resources.

Key takeaways:

- Authentication verifies who is making a request.
- Authorization determines what that requester can access.
- OAuth 2.1 provides a framework for authorization in HTTP-based MCP applications.
- The authorization server issues access tokens.
- The MCP server validates tokens and enforces permissions.
- Scopes describe the permissions required for operations.
- RBAC and ABAC help implement access-control policies.
- Token audience validation prevents tokens from being used against unintended services.
- STDIO servers generally use host or environment-based credentials instead of the MCP HTTP OAuth flow.
- Authorization must be enforced on the server side.

Understanding these concepts helps you build MCP applications that protect sensitive data and prevent unauthorized tool execution.

## 27. Further Reading

- [MCP Authorization Specification](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)
- [MCP Authorization Server Discovery](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/authorization-server-discovery)
- [MCP Security Best Practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)
- [OAuth 2.0 Resource Indicators (RFC 8707)](https://www.rfc-editor.org/rfc/rfc8707)
- [OAuth 2.0 Protected Resource Metadata (RFC 9728)](https://www.rfc-editor.org/rfc/rfc9728)
- [OAuth 2.1 Draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)

---

## Next Topic

`25-mcp-error-handling.md`
