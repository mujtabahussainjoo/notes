# 06. Multi-Tenant Isolation

## 1. Simple meaning

A tenant is a customer, company or organization using the same SaaS application.

Multi-tenant isolation means one tenant must not access another tenant's data, prompts, files, vector records, conversations or usage information.

Example: Company A must never retrieve Company B's support documents, even if both use the same AI assistant.

## 2. Request flow

```mermaid
flowchart TD
 A[Incoming request] --> B[Authenticate identity]
 B --> C[Resolve tenant from trusted identity]
 C --> D[Authorize user for tenant]
 D --> E[Apply tenant filter to every data query]
 E --> F[Retrieve tenant-scoped documents]
 F --> G[Call model with authorized context]
 G --> H[Return response]
```

## 3. Common isolation patterns

| Pattern | Description | Trade-off |
|---|---|---|
| Shared database, tenant_id column | Rows include tenant identifier | Lower cost; strict query enforcement required |
| Separate schema per tenant | Each tenant has own schema | Better separation; more operations |
| Separate database per tenant | Dedicated database | Stronger isolation; higher cost and complexity |
| Hybrid | Different tiers use different isolation | Flexible, but more complex |

For vector databases, every record should carry tenant metadata and every search must apply a server-enforced tenant filter. A filter supplied directly by the client must not be trusted.

## 4. Example: enforce tenant scope

```python
from fastapi import Depends, FastAPI
from sqlalchemy import select

app = FastAPI()

@app.get("/documents")
async def list_documents(user=Depends(authenticated_user)):
    # tenant_id comes from the verified identity/session,
    # not from an untrusted query parameter.
    stmt = select(Document).where(
        Document.tenant_id == user.tenant_id
    )
    return await database.fetch_all(stmt)
```

This is a simplified sketch. Ensure the database session, ORM model and authentication dependency are configured correctly. Apply the same rule to reads, writes, updates, deletes, caches, background jobs and vector searches.

## 5. Common data-leak paths

- Missing tenant filter in one SQL query.
- Vector search without a tenant condition.
- Cache key does not include tenant identity.
- Shared object-storage paths are guessable.
- Background worker processes a job using the wrong tenant context.
- Logs or traces expose another tenant's prompts or documents.
- Tenant ID is accepted from the request body without authorization.

## 6. Security checklist

- Resolve tenant from verified claims or server-side membership.
- Verify the user is a member of that tenant.
- Enforce tenant filters in the data-access layer.
- Include tenant scope in cache keys.
- Use separate storage prefixes and access policies.
- Test cross-tenant access attempts.
- Audit sensitive access.
- Avoid putting raw customer data into logs.
- Apply per-tenant rate and cost limits.

## 7. Interview questions

1. What is multi-tenancy?
2. How would you isolate tenants in PostgreSQL?
3. How do you secure vector search in a multi-tenant RAG system?
4. Why must tenant ID not be trusted from the frontend?
5. How would you test for cross-tenant data leakage?

## Remember

Tenant isolation must be enforced by the backend and data layer on every access, not by the prompt or frontend.
