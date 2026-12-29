# Research-Agent

Ask a question and get a report with a summary, key findings and links to the sources. The API gives you a job ID straight away. You can check progress while the worker reads the pages and writes the report.

**Use this on a trusted development machine.** The website has no sign-in. Everyone shares one local account. Anyone who can reach the API and knows a job ID can read its results.

[Run with Docker](DOCKER.md) · [How authentication works](AUTHENTICATION.md) · [API examples](AIproject/README.md) · [Worker stages](AIProject-Worker/README.md)

## Try a question

1. Follow the [setup guide](DOCKER.md) to choose a model and start the services.
2. Open [the website](http://localhost:3000). Try “When does a PostgreSQL index speed up a query?”
3. Choose `QUICK` and submit. The page checks the job every second and shows the report when it is ready.

Your question may go to a search service and a model provider. Use sample data while testing.

## Choose how much work to do

Every job searches for pages, reads them, summarizes them and builds a report.

| Depth | Extra steps | Default limit on pages to read |
| --- | --- | ---: |
| `QUICK` | Skips the claim check and the search for similar saved pages | 3 |
| `STANDARD` | Looks for similar saved pages and can check claims | 5 |
| `DEEP` | Adds a review of different views and gaps in the evidence | 10 |

The worker uses the lower of the depth limit and your `maxSources` setting. For example, a `DEEP` job with `maxSources` set to 5 still reads at most 5 pages. Set `factCheck` to `false` to skip the check in `STANDARD` or `DEEP`.

**Read the sources before relying on a claim.** The check counts matching words. Two sentences can share the same words and reach opposite conclusions.

## How a question becomes a report

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Spring API
    participant D as PostgreSQL
    participant Q as Redis
    participant W as Python worker
    B->>A: Submit question
    A->>D: Save pending job
    A->>Q: Publish job ID after commit
    A-->>B: 202 with job ID and poll URL
    W->>Q: Read job ID
    W->>A: Get details with worker token
    loop Each stage
        W->>A: Send progress with worker token
    end
    W->>A: Send report or failure with worker token
    A->>D: Save result
    B->>A: Check status
    A-->>B: Return report or error
```

The browser can check status throughout the job. Redis carries the job ID. The worker sends results directly to the API over HTTP. Only the API writes jobs and reports to PostgreSQL.

## Where to start reading the code

| Component | What it does |
| --- | --- |
| [Website](frontend/app.js) and [nginx](frontend/nginx.conf) | Send the question, forward `/api/` requests and display progress. |
| [Spring Boot API](AIproject/README.md) | Validate requests, save jobs and check the worker token. |
| [Redis publisher](AIproject/src/main/java/com/ResearchAgent/AIproject/service/RedisJobPublisherService.java) | Put each new job ID on the stream. |
| [Python worker](AIProject-Worker/README.md) | Read job IDs, run the research steps and send results back. |
| [Weaviate client](AIProject-Worker/worker/core/hyde.py) | Save passages and find similar pages for later questions. |
