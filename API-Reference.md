<h2><span>1. Overview</span></h2><p><span>Nodra Desk provides a REST API for authentication, metadata, document operations, registered methods, and application services.</span></p><p><strong><span>Base URL</span></strong></p><pre><code><span>http://127.0.0.1:8080</span></code></pre><p><strong><span>API prefix</span></strong></p><pre><code><span>/api/v1</span></code></pre><p><strong><span>Content type</span></strong></p><pre><code><span>Content-Type: application/json</span></code></pre><p><span>The API uses JSON request and response bodies.</span></p><h2><span>2. Authentication</span></h2><p><span>Nodra Desk uses database-backed session tokens.</span></p><p><span>For protected endpoints, include the session token in the Authorization header:</span></p><pre><code><span>Authorization: Bearer YOUR_SESSION_TOKEN</span></code></pre><h3><span>2.1 Login</span></h3><pre><code><span>POST /api/v1/auth/login</span></code></pre><p><span>Request:</span></p><pre><code><span>{
  "email": "admin@example.com",
  "password": "your-password"
}</span></code></pre><p><span>Successful response (</span><code><span>200 OK</span></code><span>):</span></p><pre><code><span>{
  "token": "SESSION_TOKEN",
  "expires_at": "2026-12-14T12:00:00Z",
  "user": {
    "id": 1,
    "email": "admin@example.com",
    "roles": [
      "Administrator"
    ]
  }
}</span></code></pre><p><span>Possible errors:</span></p>
Status | Description
-- | --
400 | Invalid login request
401 | Invalid email or password
403 | User account is inactive
500 | Internal server error

<h2><span>13. API Coverage and Future Improvements</span></h2><p><span>The following capabilities are not currently exposed as HTTP endpoints:</span></p><ul><li><p><span>Current session information.</span></p></li><li><p><span>Logout.</span></p></li><li><p><span>Document list/search with filters and pagination.</span></p></li><li><p><span>Bulk document operations.</span></p></li><li><p><span>Automatic OpenAPI specification generation.</span></p></li><li><p><span>A public method catalogue.</span></p></li></ul><p><span>The authentication service has current-session and logout functionality internally, but corresponding HTTP routes are not registered.</span></p><p><span>These features can be added as the framework API evolves.</span></p><div><hr></div><p><strong><span>API Version:</span></strong><span> v1</span></p><p><strong><span>Base Path:</span></strong><span> </span><code><span>/api/v1</span></code></p><p><strong><span>Status:</span></strong><span> Documentation based on the currently registered HTTP routes and handlers. Update this reference whenever the API implementation changes.</span></p>