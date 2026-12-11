# 04. Model Fallback

## 1. Simple meaning

Model fallback means switching to an alternative model or provider when the primary model cannot serve a request.

Example: Your primary model provider has an outage or returns a temporary rate-limit error. Your application may retry safely or route the request to a configured backup model.

Fallback is a reliability mechanism, not a guarantee that every backup model gives identical answers.

## 2. Basic flow

```mermaid
flowchart TD
 A[Request] --> B[Primary model]
 B --> C{Success?}
 C -- Yes --> D[Validate output]
 C -- No --> E{Retryable failure?}
 E -- Yes --> F[Bounded retry with backoff]
 F --> B
 E -- No --> G[Backup model if policy allows]
 G --> H{Backup success?}
 H -- Yes --> D
 H -- No --> I[Graceful error or human handoff]
 D --> J[Return response]
```

## 3. Failure types

| Failure | Typical handling |
|---|---|
| Timeout | Retry with strict limit, then fallback |
| 429 rate limit | Respect retry guidance; use backoff or another quota |
| 5xx provider error | Retry selectively, then fallback |
| Invalid API key / 401 | Do not repeatedly retry; alert operator |
| Bad request / 400 | Fix request; fallback usually will not solve it |
| Invalid model output | Validate, optionally repair once, then safe failure |
| Safety refusal | Do not bypass safety by switching models to force an answer |

## 4. Important design controls

- **Timeout:** maximum time to wait for a provider.
- **Retry:** repeat only transient failures.
- **Exponential backoff:** increase wait time between attempts.
- **Jitter:** add randomness so many clients do not retry together.
- **Circuit breaker:** temporarily stop calling a failing provider.
- **Fallback policy:** choose a compatible backup with known capabilities.
- **Output validation:** check schema and business rules after either model.
- **Budget and latency limits:** prevent fallback from creating runaway cost.

## 5. Simplified Python example

```python
import asyncio

async def generate(prompt: str):
    try:
        return await asyncio.wait_for(
            primary_model.ainvoke(prompt),
            timeout=8,
        )
    except (TimeoutError, PrimaryProviderTemporaryError):
        # Backup must be configured and approved for this data class.
        return await asyncio.wait_for(
            backup_model.ainvoke(prompt),
            timeout=8,
        )
```

The exception classes are illustrative. Use the actual exception types from your provider SDK. Add bounded retries, logging, output validation and cancellation handling in production.

## 6. Things people forget

- Backup models may not support the same tools, JSON schema or context size.
- Model outputs can differ; test the fallback path separately.
- Do not send confidential data to a provider that is not approved for it.
- Record which provider and model served each request.
- Avoid retrying non-idempotent tool actions without an idempotency strategy.

## 7. Interview questions

1. What is model fallback?
2. When should you retry and when should you fallback?
3. What is a circuit breaker?
4. How do you keep primary and backup model outputs compatible?
5. How would you test a provider outage?

## Remember

A reliable AI application needs a safe failure path, not just a second model name.
