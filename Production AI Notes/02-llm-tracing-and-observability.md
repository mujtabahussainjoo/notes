# 02. LLM Tracing and Observability

## 1. Simple meaning

Observability means understanding what an application is doing by examining its outputs from logs, metrics and traces.

LLM tracing records the steps of one AI request: prompt construction, retrieval, model call, tool calls, validation and final response.

Without tracing, a user saying "the answer is wrong" gives us very little information about the cause.

## 2. Trace of a RAG request

```mermaid
flowchart TD
 A[Incoming request] --> B[API validation]
 B --> C[Retrieve documents]
 C --> D[Build prompt]
 D --> E[LLM call]
 E --> F[Validate answer]
 F --> G[Return response]
 B -. span .-> H[Trace]
 C -. span .-> H
 D -. span .-> H
 E -. span .-> H
 F -. span .-> H
```

A **trace** represents the complete request. A **span** represents one operation inside it.

## 3. Logs, metrics and traces

| Signal | What it tells us | Example |
|---|---|---|
| Logs | What happened | Provider returned 429 |
| Metrics | How often or how much | p95 latency is 3 seconds |
| Traces | Where time or failure occurred | Retrieval took 1.8 seconds |

Useful LLM metrics:
- Request count and error rate.
- Input/output token count and estimated cost.
- Time to first token and total latency.
- Retrieval duration and number of chunks.
- Tool-call success and failure.
- Model, prompt version and tenant identifier (use safe identifiers).
- Evaluation quality and user feedback.

## 4. Trace design

For every request, create a correlation/request ID. Add spans for:
1. API request.
2. Authentication and tenant resolution.
3. Retrieval or database access.
4. Prompt assembly.
5. Model request.
6. Tool execution.
7. Output validation.

Record model name, prompt version, token usage, duration and status. Do not log secrets, access tokens, passwords, payment data or unnecessary personal data. Prompt and response content can contain sensitive information; redact it or store it only under an approved retention and access policy.

## 5. Simple timing example

```python
import time
import logging

logger = logging.getLogger(__name__)

def call_model_with_timing(prompt: str):
    started = time.perf_counter()
    try:
        result = model_call(prompt)  # Replace with your provider SDK call
        duration = time.perf_counter() - started
        logger.info(
            "llm_call_success duration_seconds=%.3f model=%s",
            duration,
            "configured-model",
        )
        return result
    except Exception:
        duration = time.perf_counter() - started
        logger.exception("llm_call_failed duration_seconds=%.3f", duration)
        raise
```

In production, use structured logs and distributed tracing instrumentation rather than relying only on print statements.

## 6. Common tools

- OpenTelemetry: vendor-neutral instrumentation standard.
- Langfuse: LLM tracing, prompt management and evaluation features.
- LangSmith: tracing and evaluation for LangChain/LangGraph workflows.
- CloudWatch: AWS logs, metrics, dashboards and alarms.
- Prometheus and Grafana: metrics collection and dashboards.

Choose tools based on your stack, privacy requirements and operational needs.

## 7. Interview questions

1. What is the difference between logs, metrics and traces?
2. How would you debug a slow RAG request?
3. What is a trace and what is a span?
4. Which LLM metrics would you monitor in production?
5. Why should prompts and responses not automatically be written to plain logs?

## Remember

Tracing answers **where and why** a request became slow, expensive or incorrect.
