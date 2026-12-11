# Production AI Engineering Notes

Simple, interview-focused notes for building reliable, secure, observable and cost-aware GenAI applications.

> This folder is separate from `IMP AI Notes`. Existing notes are not modified.

## Learning path

1. [Token and Cost Optimization](01-token-and-cost-optimization.md)
2. [LLM Tracing and Observability](02-llm-tracing-and-observability.md)
3. [Prompt Versioning](03-prompt-versioning.md)
4. [Model Fallback](04-model-fallback.md)
5. [Evaluation Datasets and Regression Testing](05-evaluation-and-regression-testing.md)
6. [Multi-Tenant Isolation](06-multi-tenant-isolation.md)
7. [Authentication and Authorization](07-authentication-and-authorization.md)
8. [API Security](08-api-security.md)

## How to study each topic

- First understand the simple explanation and diagram.
- Explain the example aloud without reading.
- Run or adapt the code in a small FastAPI project.
- Answer the interview questions at the end.
- Add mistakes and lessons from practice to your own revision log.

## Production AI request flow

```mermaid
flowchart TD
    A[Client] --> B[API Gateway]
    B --> C[Authentication]
    C --> D[Tenant and permission checks]
    D --> E[Rate and budget limits]
    E --> F[Versioned prompt]
    F --> G[Model router and fallback]
    G --> H[LLM]
    H --> I[Output validation]
    I --> J[Response]
    B -. traces and metrics .-> K[Observability]
    G -. token and cost data .-> K
    I -. evaluation samples .-> L[Evaluation and regression]
```

## Important production principle

The LLM should not be trusted to enforce security, permissions, tenant boundaries, prices, payments or other business rules. Enforce these in deterministic backend code and verify every sensitive action.

## Scope

These notes are educational. Provider SDKs and cloud services change; check the official documentation for the exact API and configuration used by your project.
