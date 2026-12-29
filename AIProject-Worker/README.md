# Python research worker

The worker reads a job ID from Redis, asks the Spring API for the question and sends back a report. The API handles all writes to PostgreSQL.

[Start the services](../DOCKER.md) · [How the worker token works](../AUTHENTICATION.md) · [Client API](../AIproject/README.md)

## Follow a job in the code

1. [main.py](main.py) starts the Redis [consumer](worker/core/consumer.py). Workers in the same group share new messages.
2. [java_api.py](worker/core/java_api.py) adds `X-Worker-Token` to each API request. It fetches the question, domain, depth, source limit and claim check setting.
3. [orchestrator.py](worker/core/orchestrator.py) chooses the steps and sends progress **before** each step. The percentages mark the start of a step. They do not measure time remaining.
4. The worker sends the report to `/complete`. If processing raises an error, it tries to send the error to `/fail`.
5. When the run returns, the consumer tells Redis it handled the message. If the failure request also fails, the message can stay pending.

## What each step does

| Start | Step | Work |
| ---: | --- | --- |
| 10% | [Search](worker/agents/search.py) | Break the question into searches, check the [Redis search cache](worker/core/cache_service.py), search the web and rank links. |
| 25% | [Scrape](worker/agents/scraper.py) | Read pages in parallel, extract the text and split it into overlapping sections. |
| 55% | [Summarize](worker/agents/summarizer.py) | Summarize each page and merge the summaries. |
| 75% | [Check claims](worker/agents/fact_checker.py) | Compare words in the claims with words on the pages. Skip this step for `QUICK` or when `factCheck` is false. |
| 88% | [Analyze](worker/agents/analyst.py) | For `DEEP` only, look for different views and missing evidence. |
| 95% | [Build](worker/agents/report_builder.py) | Collect the findings, sources and timing details for the API. |

The API sets progress to 100% when it saves the report.

### How the worker finds related pages

For `STANDARD` and `DEEP`, [HyDE](worker/core/hyde.py) asks the model for up to three possible answers. It turns them into lists of numbers called embeddings and looks for similar passages in [Weaviate](worker/db/collections.py). The possible answers help find links. The worker reads the linked pages for evidence.

The search step gives these links 20 extra ranking points. If the lookup fails, web search can still run. After scraping, a background task saves passages with their source URLs and the original question. Use sample questions while testing.

### What the confidence score means

The worker extracts up to 12 claims. For each one, it finds the page with the highest share of matching words. The required match is 70% for general or other topics, 75% for technical topics and 85% for medical or legal topics. See [domain settings](worker/core/config/domain.py).

If 8 of 10 claims meet the threshold, the score is 0.8. This measures word overlap. For example, “the index is useful” and “the index is not useful” score a full match because the check ignores words with three letters or fewer. Check the original sources for meaning, numbers and context.

## Limits and recovery

| Setting | Effect |
| --- | --- |
| `MAX_CONCURRENT_JOBS` | Up to 3 jobs run at a time by default. More tasks can wait in memory. |
| `LLM_GLOBAL_CONCURRENCY` | Limits simultaneous model calls through the [limiter](worker/core/limiter.py). HyDE calls the model directly. |
| `MAX_SOURCES_QUICK`, `MAX_SOURCES_STANDARD`, `MAX_SOURCES_DEEP` | The scraper defaults to 3, 5 and 10 pages. It needs two readable pages unless the request asks for just one. |
| `REDIS_JOB_STREAM` and `REDIS_JOB_GROUP` | The API and worker should agree on the stream and group names. Defaults are `research:jobs:stream` and `research:workers`. |

The [Compose file](../docker-compose.yml) passes only the settings listed under each service. For example, adding source limits to the root `.env` alone will not change the worker container.

The [model client](worker/core/llm.py) retries rate limits, timeouts and connection errors. Its retry wrapper allows five attempts. Job recovery is separate. The consumer reads new entries only. It does not reclaim older pending entries or move failed jobs to a dead-letter stream.

## How to improve recovery

- Make repeated callbacks safe. If the API saves a report but the worker misses the reply, a later failure message should leave the completed job alone.
- Then let a worker take over abandoned Redis messages. Limit retries and keep messages that still fail in a separate stream for review.
- Test by stopping a worker after it reads a job. After recovery, check that the job has one final result and no duplicate sources.
