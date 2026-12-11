# 07. Authentication and Authorization

## 1. Simple meaning

These two concepts answer different questions:

- **Authentication (AuthN):** Who are you?
- **Authorization (AuthZ):** What are you allowed to do?

Example: A user signs in successfully (authentication), but may only view their own orders (authorization).

## 2. Request security flow

```mermaid
flowchart TD
 A[Client request] --> B[Present session or access token]
 B --> C[Verify identity]
 C --> D{Valid identity?}
 D -- No --> E[401 Unauthorized]
 D -- Yes --> F[Check permission and resource ownership]
 F --> G{Allowed?}
 G -- No --> H[403 Forbidden]
 G -- Yes --> I[Perform operation]
```

## 3. Common authentication methods

| Method | Simple meaning | Typical use |
|---|---|---|
| Session cookie | Server tracks a logged-in session | Browser applications |
| OAuth 2.0 | Delegated authorization framework | Accessing APIs on a user's behalf |
| OpenID Connect | Identity layer built on OAuth 2.0 | User login and identity |
| JWT access token | Signed token carrying claims | Stateless API authentication |
| API key | Secret identifying an application/client | Server-to-server integrations |

A JWT is not automatically encrypted. Do not put secrets or sensitive personal information in its payload. Validate signature, issuer, audience, expiry and allowed algorithms.

## 4. Authorization models

- **RBAC:** permissions are grouped by role, such as admin, support agent and customer.
- **ABAC:** decisions use attributes, such as department, tenant, resource owner or time.
- **Resource-level checks:** verify that the user can access this specific order, document or conversation.

A role alone is not enough. A customer role must not allow a customer to read every customer's orders.

## 5. FastAPI example

```python
from fastapi import Depends, HTTPException

async def require_admin(user=Depends(get_current_user)):
    if "admin" not in user.roles:
        raise HTTPException(status_code=403, detail="Forbidden")
    return user

@app.delete("/documents/{document_id}")
async def delete_document(
    document_id: str,
    user=Depends(require_admin),
):
    # Also check tenant and resource ownership here.
    return await document_service.delete(document_id)
```

This is illustrative. `get_current_user` must verify the credential cryptographically or through a trusted session store. Never accept a role supplied by the client as proof of permission.

## 6. Common HTTP status codes

| Code | Meaning |
|---|---|
| 200 | Request succeeded |
| 201 | Resource created |
| 400 | Invalid request |
| 401 | Missing or invalid authentication |
| 403 | Authenticated but not allowed |
| 404 | Resource not found |
| 429 | Rate limit exceeded |
| 500 | Server error |

Some systems intentionally return 404 instead of 403 to avoid revealing that a resource exists.

## 7. Interview questions

1. Explain authentication vs authorization.
2. What is the difference between OAuth 2.0 and OpenID Connect?
3. What is inside a JWT and how do you validate it?
4. Explain RBAC vs ABAC.
5. How would you protect an order API so users can only see their own orders?

## Remember

First prove the identity. Then check permission for the exact action and resource.
