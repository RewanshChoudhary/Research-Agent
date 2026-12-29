# Who can use the API?

Research-Agent checks the identity of the **Python worker** using a shared secret. It does not ask people to sign in. These are separate questions.

| Request | What the API checks |
| --- | --- |
| Submit a question | Checks the form fields. Every job uses the same local account. |
| Read status or a report | Looks up the job ID. There is no check that the caller owns the job. |
| Fetch work or send progress, a report or a failure | Checks the worker token on each request before the controller runs. |

A job ID tells the API **which job** to load. It does not tell the API **who is asking**.

## Follow one request

### 1. The browser creates a job

[app.js](frontend/app.js) sends `POST /api/research/send` as JSON. In Docker, [nginx](frontend/nginx.conf) forwards `/api/` to Spring. The browser needs no worker token.

[ClientResearchController](AIproject/src/main/java/com/ResearchAgent/AIproject/controller/ClientResearchController.java) checks the request body and calls [ResearchRequestService.createRequest()](AIproject/src/main/java/com/ResearchAgent/AIproject/service/ResearchRequestService.java). The service gets the account from [LocalUserService](AIproject/src/main/java/com/ResearchAgent/AIproject/service/LocalUserService.java).

```java
UserEntity user = localUserService.getOrCreateLocalUser();
```

That method finds or creates one database record. The API never asks the browser to prove it owns that account. The API key stored on the record is not a sign-in step.

Spring saves a `PENDING` job in PostgreSQL. Once the database commits, the API publishes the job ID to Redis. The browser gets `202 Accepted`, a job ID and a URL to check progress.

### 2. The worker adds a token

[consumer.py](AIProject-Worker/worker/core/consumer.py) reads the ID from Redis. The worker gets the question and settings from Spring. It uses [java_api.py](AIProject-Worker/worker/core/java_api.py) for all four requests.

```python
def worker_headers() -> dict[str, str]:
    return {"X-Worker-Token": WORKER_TOKEN}
```

[Docker Compose](docker-compose.yml) gives both services the same `WORKER_TOKEN`. In Spring, [application.properties](AIproject/src/main/resources/application.properties) maps it to `app.worker.token`. The worker sends the value in an HTTP header. The model provider has a separate key.

### 3. Spring checks the header

[WebMvcConfig](AIproject/src/main/java/com/ResearchAgent/AIproject/config/WebMvcConfig.java) registers the check for paths under `/internal/`.

```java
registry.addInterceptor(workerInterceptor)
    .addPathPatterns("/internal/**");
```

[WorkerInterceptor.preHandle()](AIproject/src/main/java/com/ResearchAgent/AIproject/auth/WorkerInterceptor.java) runs before the controller.

```java
String token = request.getHeader("X-Worker-Token");
if (!workerToken.equals(token)) {
    response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
    response.setContentType("application/json");
    response.getWriter().write("{\"error\":\"Invalid worker token\"}");
    return false;
}
return true;
```

If the header is missing or wrong, the API returns **401 Unauthorized** and stops. If it matches, Spring continues to [WorkerJobController](AIproject/src/main/java/com/ResearchAgent/AIproject/controller/WorkerJobController.java). The API can still reject a bad request body or an unknown job ID.

### 4. The worker reports progress

All paths below start with `/internal/worker/jobs/{jobId}`. The worker calls the API directly. The website only forwards `/api/`.

| Method | Path after the job ID | Success | What happens |
| --- | --- | --- | --- |
| GET | No extra path | 200 | Read the question and settings. |
| PATCH | `/status` | 204 | Save the stage and progress before each step. |
| POST | `/complete` | 200 | Save the report, sources and completed status together. |
| POST | `/fail` | 200 | Save the error and mark the job as failed. |

[WorkerJobService](AIproject/src/main/java/com/ResearchAgent/AIproject/service/WorkerJobService.java) makes the database changes. The browser keeps calling the status URL with no token. A completed status response can already contain the full report.

## If a worker request returns 401

1. Check which service returned the error. A model provider checks its own key.
2. For a Spring error, check that the API and worker use the same private `WORKER_TOKEN`. Keep its value out of logs.
3. Apply the [Docker settings](DOCKER.md) to both services and submit a new test job. The old job may still be pending because the failure request needs the same token.

## Before sharing the app with other users

These are proposed changes. The current code does not enforce them.

- **Sign people in.** Use the signed-in account when creating jobs. Check the owner on both the status and report routes. Test that a second account cannot read either response.
- **Keep credentials separate.** Remove the default worker secret. In [the model client](AIProject-Worker/worker/core/llm.py), remove the NVIDIA fallback that uses the worker token when the provider key is missing. Test that each service stops at startup if a required secret is missing.
- **Limit access to internal services.** Keep the API and data ports private. Use encrypted connections between hosts. Test that the website only forwards the intended client routes.
