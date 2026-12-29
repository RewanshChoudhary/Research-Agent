# Research-Agent

Research-Agent turns a question into a short report. It searches the web, reads pages and returns a summary, key findings and links to the sources.

**Run locally with sample questions.** Anyone who can reach the API and knows a job ID can read its results.

[Run with Docker](DOCKER.md) · [API examples](AIproject/README.md) · [Worker stages](AIProject-Worker/README.md)

## Try a short demo

1. Follow the [setup guide](DOCKER.md) to choose a model and start the services.
2. Open [the website](http://localhost:3000) and ask “When does a PostgreSQL index speed up a query?”
3. Choose **Technical**, **Quick**, **3 sources** and **JSON**. Click **Run**. The page checks progress every second.
4. Read `summary` and `keyFindings`. Open a URL in `sources` and compare the finding with the original page.
5. For a longer comparison, run the same question on **Deep**. Look in `analystInsights` for different views or missing evidence.

The worker may send your question to a search service and a model provider.

## Choose a research depth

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
    W->>A: Get the question and settings
    loop Each stage
        W->>A: Send progress
    end
    W->>A: Send report or failure
    A->>D: Save result
    B->>A: Check status
    A-->>B: Return report or error
```

The browser can check status throughout the job. Redis carries the job ID. The worker sends results directly to the API over HTTP. Only the API writes jobs and reports to PostgreSQL.

## Where to start reading the code

| Component | What it does |
| --- | --- |
| [Website](frontend/app.js) and [nginx](frontend/nginx.conf) | Send the question, forward `/api/` requests and display progress. |
| [Spring Boot API](AIproject/README.md) | Validate the question, save the job and return the report. |
| [Redis publisher](AIproject/src/main/java/com/ResearchAgent/AIproject/service/RedisJobPublisherService.java) | Put each new job ID on the stream. |
| [Python worker](AIProject-Worker/README.md) | Read job IDs, run the research steps and send results back. |
| [Weaviate client](AIProject-Worker/worker/core/hyde.py) | Save passages and find similar pages for later questions. |

## What to improve next

These are ideas for the next version. Each one uses the services already in the project.

1. **Link each finding to its source.** Keep a short source ID with each page summary. In [the report builder](AIProject-Worker/worker/agents/report_builder.py), let findings refer only to IDs from pages the worker actually summarized. Show the matching links beside each finding.
2. **Make the report easy to read.** In [the website](frontend/app.js), show the summary, findings and sources as separate sections. Keep raw JSON available for developers. Hide format choices that do not work yet.
3. **Be clear about weak evidence.** Label the current score as word overlap. If only one source supports a finding, say so. If the worker cannot find support, leave the claim out or mark it as uncertain.
