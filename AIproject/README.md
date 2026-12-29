# Spring Boot API

The API saves questions, gives each job an ID and returns the result when the worker finishes. It uses Java 25, Spring Boot 4.0.3, PostgreSQL and Redis.

[Start the services](../DOCKER.md) · [Authentication and worker routes](../AUTHENTICATION.md) · [Python worker](../AIProject-Worker/README.md)

## Submit a question

The following examples use the default local API port. The client routes have no login. Use sample questions on a trusted machine.

```bash
curl -i http://localhost:8080/api/research/send \
  -H 'Content-Type: application/json' \
  -d '{
    "query": "When does a PostgreSQL index speed up a query?",
    "domain": "TECHNICAL",
    "depth": "STANDARD",
    "factCheck": true,
    "maxSources": 5,
    "outputFormat": "JSON"
  }'
```

A successful response has status `202 Accepted`. The `Location` header and `pollUrl` point to the same status route. Here are the fields to use next.

```json
{
  "jobId": "c4fe5148-7c8b-495d-97d0-263ec30bce2e",
  "status": "PENDING",
  "pollUrl": "/api/research/jobs/c4fe5148-7c8b-495d-97d0-263ec30bce2e"
}
```

The response also includes `createdAt` and `estimatedTimeSeconds`. The estimate is fixed at 30 seconds. A job can take longer.

### Request fields

| Field | What to send |
| --- | --- |
| `query` | A question of up to 500 characters. It cannot be blank. |
| `domain` | `GENERAL`, `TECHNICAL`, `MEDICAL`, `LEGAL` or `OTHER`. The default is `GENERAL`. |
| `depth` | `QUICK`, `STANDARD` or `DEEP`. The default is `STANDARD`. |
| `factCheck` | Defaults to `true`. Quick jobs always skip this step. |
| `maxSources` | An integer from 1 to 20. The default is 5. The worker also applies a limit for each depth. |
| `outputFormat` | Use `JSON`. The API accepts `MARKDOWN` and `PLAIN`, but the service does not pass this choice on. The report still comes back as JSON. |

See [ResearchRequest](src/main/java/com/ResearchAgent/AIproject/persistence/dto/ResearchRequest.java) for field checks and [ResearchRequestService](src/main/java/com/ResearchAgent/AIproject/service/ResearchRequestService.java) for the values saved with a job.

## Read the result

Replace the example ID with the `jobId` from your response.

```bash
JOB_ID='c4fe5148-7c8b-495d-97d0-263ec30bce2e'
curl -i "http://localhost:8080/api/research/jobs/$JOB_ID"
```

| Status | What to do |
| --- | --- |
| `PENDING` | The API saved the job. Check again later. |
| `PROCESSING` | Read `currentStage` and `progressPercent`. |
| `COMPLETED` | Stop polling and read `report`. |
| `FAILED` | Stop polling and read `error.message`. |

To fetch just the report after completion, use the same ID.

```bash
curl -i "http://localhost:8080/api/research/jobs/$JOB_ID/report"
```

[ResearchReportMapper](src/main/java/com/ResearchAgent/AIproject/service/ResearchReportMapper.java) builds the summary, key findings, source list and timing details. A report can also include a claim check and deeper analysis.

## How the API stores work

1. [ClientResearchController](src/main/java/com/ResearchAgent/AIproject/controller/ClientResearchController.java) accepts the question. The service assigns the shared local account and saves the job.
2. After the database commits, [RedisJobPublisherService](src/main/java/com/ResearchAgent/AIproject/service/RedisJobPublisherService.java) sends the job ID to `research:jobs:stream`. If that step fails, the saved job can stay pending.
3. [WorkerJobController](src/main/java/com/ResearchAgent/AIproject/controller/WorkerJobController.java) handles the worker's requests. [WorkerJobService.completeJob()](src/main/java/com/ResearchAgent/AIproject/service/WorkerJobService.java) saves the report, sources and final job status in one transaction. If one write fails, the database rolls back all three.

### How to prevent lost jobs

One improvement is to save a small “ready to send” row with the job in the same database transaction. A separate process can send that row to Redis and mark it as sent. This is called a transactional outbox. Test it by interrupting Redis after the database commit and checking that the job runs when Redis returns. Make repeat deliveries safe first.

## Common errors

| Response | Meaning |
| --- | --- |
| `400 Validation failed` | Read `details` for fields such as a blank question or an invalid source count. |
| `400 Job not found` | Check the job ID. The current [error handler](src/main/java/com/ResearchAgent/AIproject/exception/GlobalExceptionHandler.java) maps this case to 400. |
| `400 Report not found` | Check job status first. A pending or failed job may have no report. |
| `401 Invalid worker token` | A worker request failed the [token check](../AUTHENTICATION.md). |

## License

MIT
