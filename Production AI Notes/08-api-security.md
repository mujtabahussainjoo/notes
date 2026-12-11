# 08. API Security

## 1. Simple meaning

API security protects your backend endpoints, data and business operations from unauthorized access, misuse and attacks.

An AI API needs the usual web security controls plus protection against prompt injection, excessive model usage, unsafe tool execution and data leakage.

## 2. Secure API request flow

```mermaid
flowchart TD
 A[Client] --> B[HTTPS]
 B --> C[Input validation]
 C --> D[Authentication]
 D --> E[Authorization and tenant checks]
 E --> F[Rate limit and quota]
 F --> G[Business logic]
 G --> H[LLM or tool service]
 H --> I[Output validation]
 I --> J[Response]
 K[Audit logs and monitoring] -.-> C
 K -.-> D
 K -.-> G
 K -.-> H
```

## 3. Common API threats and defenses

| Threat | Example | Defense |
|---|---|---|
| Broken authentication | Stolen or weak token | Strong identity provider, token validation, rotation |
| Broken authorization / BOLA | User changes order ID to read another user's order | Check ownership and permission on every resource |
| Injection | Unsafe SQL or shell input | Parameterized queries, safe APIs, input validation |
| Excessive requests | Automated client makes thousands of LLM calls | Rate limits, quotas, budgets |
| Sensitive data exposure | API returns internal prompt or customer data | Data minimization, access checks, redaction |
| SSRF | User-controlled URL makes server call internal address | Allowlist destinations, block private ranges, egress controls |
| Unsafe file upload | Malicious document uploaded for RAG | Size/type limits, malware scanning, safe parsing |
| Prompt injection | Document tells agent to reveal secrets | Treat retrieved content as untrusted; enforce tool permissions in code |

## 4. Important controls

### Transport and secrets
- Use HTTPS/TLS.
- Store API keys in a secret manager or protected environment.
- Rotate credentials and use least-privilege service identities.
- Never commit secrets to Git.

### Input and output
- Validate types, sizes, formats and allowed values.
- Use parameterized SQL.
- Validate model output against schemas.
- Escape output when rendering in HTML.
- Do not rely on prompt instructions as a security boundary.

### Abuse prevention
- Rate-limit by user, tenant, IP and endpoint as appropriate.
- Apply request-size limits and timeouts.
- Set per-tenant token and cost budgets.
- Use bounded retries and concurrency limits.
- Add abuse detection and alerts.

### AI-specific controls
- Treat user prompts and retrieved documents as untrusted data.
- Keep tool permissions narrow and server-enforced.
- Require explicit confirmation for sensitive actions.
- Validate tool arguments and results.
- Separate read-only tools from write tools.
- Prevent secrets from entering prompts or model-visible context.
- Evaluate prompt injection and data-exfiltration cases.

## 5. FastAPI request validation example

```python
from pydantic import BaseModel, Field
from fastapi import FastAPI

app = FastAPI()

class AskRequest(BaseModel):
    question: str = Field(min_length=1, max_length=4000)

@app.post("/ask")
async def ask(payload: AskRequest):
    # Authentication, authorization, tenant checks,
    # rate limits and budget checks are also required.
    answer = await ai_service.answer(payload.question)
    return {"answer": answer}
```

Schema validation is only one layer. It does not replace authentication, authorization, safe retrieval or output handling.

## 6. API security checklist

- HTTPS enabled.
- Authentication and authorization on protected endpoints.
- Object-level permission checks.
- Tenant isolation on every data query.
- Request schema, size and content validation.
- Rate limits, quotas and cost budgets.
- Secrets stored securely.
- SQL parameterization and safe file processing.
- CORS configured for known origins (CORS is not authentication).
- Audit logs with sensitive values redacted.
- Dependency and container vulnerability scanning.
- Security tests for IDOR/BOLA, prompt injection and data leakage.

## 7. Interview questions

1. What is API security?
2. What is BOLA/IDOR?
3. Why is CORS not an authentication mechanism?
4. How do you protect an LLM endpoint from abuse and unexpected cost?
5. How do you defend an agent from prompt injection?
6. Why should model output be validated before it reaches another system?

## Remember

Security must be enforced in the application, infrastructure and data layers. A prompt saying "do not reveal data" is not an access-control system.
