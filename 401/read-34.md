# Reading 34: API Integration

## WHY — Why Use API Integration?

API integration allows different applications to communicate and exchange information.

For example, a weather application can request current weather conditions from an external API instead of collecting weather data itself.

## WHAT — API Server Build

### 1. What Is the Difference Between a Query String Parameter and a Path Parameter?

A **path parameter** identifies a specific resource within an API.

Example:

```text
https://our-site.com/api/v3/stuff/things
```

A **query string parameter** provides additional information, such as filtering, searching, or sorting results.

Example:

```text
https://our-site.com/api/v3/stuff?category=books
```

Query parameters begin with a question mark. Multiple query parameters are separated by an ampersand.

### 2. Construct an API URL

Given:

- Domain: `http://our-site.com`
- Version: `v3`
- Model name: `stuff`
- ID: `things`

The URL would be:

```text
http://our-site.com/api/v3/stuff/things
```

The exact URL depends on how the server defines its routes.

### 3. Explain a Dynamic API Interface to a Non-Technical Friend

A dynamic API is like a customer service desk that handles requests for different departments.

Instead of building a separate service desk for every department, one desk identifies which department the request belongs to and performs the requested task.

Similarly, a dynamic API can identify a requested data model and use a shared interface to create, retrieve, update, or delete information.

## HOW — Auth Server Build

### 1. Basic Authentication Middleware

Basic authentication uses a username and password to verify a user's identity.

The middleware:

1. Receives the Authorization header.
2. Decodes the Base64-encoded credentials.
3. Checks the username and password against stored user information.
4. Allows the request to continue if the credentials are valid.
5. Rejects invalid credentials with a 401 response.

Example header:

```text
Authorization: Basic <encoded-credentials>
```

Base64 encoding is not encryption. HTTPS is necessary to protect credentials during transmission.

### 2. Bearer Authentication Middleware

Bearer authentication uses an access token instead of requiring the user to send their username and password with every request.

The middleware:

1. Receives the Authorization header.
2. Extracts the bearer token.
3. Validates the token and its expiration.
4. Identifies the associated user.
5. Allows or rejects the request.

Example header:

```text
Authorization: Bearer <token>
```

### 3. OAuth Handshake

OAuth allows an application to receive limited access to resources from another service without collecting the user's password for that service.

A typical authorization code flow works as follows:

1. The user selects a third-party service.
2. The application redirects the user to the authorization provider.
3. The user authenticates and approves the requested permissions.
4. The provider redirects the user back with an authorization code.
5. The application exchanges the code for an access token.
6. The application uses the token to access authorized resources.

OAuth is primarily an authorization framework. OpenID Connect adds authentication capabilities for third-party login.

### 4. Explain RBAC to a Non-Technical Friend

RBAC is like a building with different employee access cards.

A visitor might only enter the lobby. An employee might access offices. A manager might access additional rooms, while an administrator might manage access throughout the building.

Each person receives permissions based on their assigned role.

## Key Takeaway

APIs allow applications to exchange information. Authentication verifies identity, authorization determines access, and middleware helps enforce these security rules before protected operations are performed.

## Resources

- [API Server Build](https://codefellows.github.io/code-401-javascript-guide/curriculum/apps-and-libraries/api-server/)
- [Auth Server Build](https://codefellows.github.io/code-401-javascript-guide/curriculum/apps-and-libraries/auth-server/)
