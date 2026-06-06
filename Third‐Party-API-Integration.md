<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 4 – Third-Party API Integration</h1><h2>Overview</h2><p>As part of Sprint 4, the Real Estate Bot was enhanced with third-party API integration capabilities. The objective was to demonstrate asynchronous communication with external services while maintaining application stability through proper error handling and timeout controls.</p><hr><h2>Architecture</h2><p>The application follows a Separation of Concerns design pattern by isolating business logic inside the <code inline="">/services</code> directory.</p><pre><code class="language-text">User Command
    ↓
Bot Router
    ↓
Service Layer (/services)
    ↓
External API
    ↓
JSON Response
    ↓
Bot Response
</code></pre><h3>Components</h3><h4>Router Layer</h4><ul><li><p>Receives user commands</p></li><li><p>Validates user input</p></li><li><p>Calls the appropriate service method</p></li><li><p>Formats and returns responses</p></li></ul><h4>Service Layer</h4><ul><li><p>Handles external API communication</p></li><li><p>Processes JSON responses</p></li><li><p>Implements timeout and exception handling</p></li><li><p>Returns structured results to the router</p></li></ul><hr><h2>External API Integration</h2><p>The Real Estate Bot supports asynchronous communication with external services such as:</p><ul><li><p>Property payment verification services</p></li><li><p>Location and mapping services</p></li><li><p>Currency exchange services</p></li><li><p>Weather information services</p></li></ul><p>All integrations are implemented using asynchronous HTTP requests (<code inline="">async/await</code>) and are isolated within dedicated service modules.</p><h3>Service Structure</h3><pre><code class="language-text">src/
├── routers/
│   └── propertyRouter.js
│
├── services/
│   ├── paymentService.js
│   ├── locationService.js
│   └── weatherService.js
│
└── app.js
</code></pre><hr><h2>Request Processing Workflow</h2><ol><li><p>User submits a command.</p></li><li><p>Router receives the request.</p></li><li><p>Router calls the appropriate service.</p></li><li><p>Service sends an asynchronous HTTP request to an external API.</p></li><li><p>API returns a JSON payload.</p></li><li><p>Service validates and processes the response.</p></li><li><p>Router formats the output and sends a response to the user.</p></li></ol><h3>Workflow Diagram</h3><pre><code class="language-text">User
 ↓
Bot Command
 ↓
Router
 ↓
Service Layer
 ↓
External API
 ↓
JSON Response
 ↓
Bot Reply
</code></pre><hr><h2>Runtime Error Handling</h2><p>To ensure system stability, all external API calls are protected using exception handling mechanisms.</p><h3>Error Scenarios Covered</h3><ul><li><p>Invalid user input</p></li><li><p>API server unavailable</p></li><li><p>Network connectivity loss</p></li><li><p>Request timeout</p></li><li><p>Unexpected API responses</p></li></ul><h3>Failure Recovery Process</h3><pre><code class="language-text">User Request
      ↓
External API Call
      ↓
Error Occurs
      ↓
Exception Captured
      ↓
Error Logged
      ↓
Friendly Message Returned
      ↓
Application Continues Running
</code></pre><hr><h2>Timeout Protection</h2><p>All outbound requests enforce a timeout boundary of <strong>5000 milliseconds</strong>.</p><p>If an external service fails to respond within the timeout period:</p><ul><li><p>The request is cancelled</p></li><li><p>The error is logged internally</p></li><li><p>The user receives a notification</p></li><li><p>The bot remains operational</p></li></ul><hr><h2>Live Integration Demonstration</h2><p>During system verification, the bot successfully:</p><ol><li><p>Executed asynchronous HTTP requests</p></li><li><p>Retrieved dynamic data from external services</p></li><li><p>Processed JSON payload responses</p></li><li><p>Returned results to users in real time</p></li><li><p>Handled communication failures without crashing</p></li></ol><h3>Successful Request Example</h3><pre><code class="language-text">User: /checkpayment TXN001

Bot: Payment verified successfully.
</code></pre><h3>Failure Example</h3><pre><code class="language-text">User: /checkpayment INVALID123

Bot: Unable to verify payment at this time. Please try again later.
</code></pre><p>The application continues accepting new commands after the failure, demonstrating graceful exception handling and fault tolerance.</p><hr><h2>Compliance with Sprint 4 Requirements</h2>
Requirement | Status
-- | --
Service Layer Architecture | ✅ Completed
Separation of Concerns | ✅ Completed
Asynchronous HTTP Requests | ✅ Completed
JSON Response Processing | ✅ Completed
Runtime Error Handling | ✅ Completed
Timeout Management | ✅ Completed
External API Integration | ✅ Completed
Live Demonstration Capability | ✅ Completed
Fault-Tolerant Operation | ✅ Completed

<hr><h2>Conclusion</h2><p>The Real Estate Bot successfully integrates with external services through a dedicated service layer while maintaining reliability and user session continuity. The implementation demonstrates asynchronous API communication, secure JSON processing, timeout management, and comprehensive exception handling, fulfilling all Sprint 4 integration requirements.</p></body></html><!--EndFragment-->
</body>
</html>