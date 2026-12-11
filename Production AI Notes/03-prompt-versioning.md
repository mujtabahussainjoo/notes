# 03. Prompt Versioning

## 1. Simple meaning

Prompt versioning means saving each important prompt change with a version number, owner, purpose and test results.

A prompt is part of application behavior. If someone changes its wording, the model's response may change. Therefore, prompts should be managed like source code.

## 2. Example

- v1: asks the model to answer support questions.
- v2: adds a rule to cite retrieved documentation.
- v3: adds a structured JSON response.

Do not silently replace v1. Keep the old version so you can compare results or roll back.

## 3. Prompt lifecycle

```mermaid
flowchart TD
 A[Create prompt v1] --> B[Save in version control]
 B --> C[Run evaluation dataset]
 C --> D{Quality and safety pass?}
 D -- No --> E[Revise prompt]
 E --> B
 D -- Yes --> F[Deploy to staging]
 F --> G[Canary or controlled release]
 G --> H[Monitor production]
 H --> I{Regression?}
 I -- Yes --> J[Rollback to known version]
 I -- No --> K[Keep release]
```

## 4. What to store

| Field | Example |
|---|---|
| Prompt ID | support_answer |
| Version | 3 |
| Purpose | Answer support questions from approved KB |
| Model compatibility | Tested model/provider |
| Variables | question, retrieved_context |
| Owner | AI platform team |
| Created date | Release date |
| Evaluation result | Dataset and score |
| Status | Draft, staging, production, retired |

Never put API keys or secrets inside prompt templates.

## 5. Simple code example

```python
PROMPTS = {
    "support_answer": {
        "1": "Answer the user's support question.",
        "2": (
            "Answer using only the supplied context. "
            "If context is insufficient, say so.\n"
            "Context: {context}\nQuestion: {question}"
        ),
    }
}

def get_prompt(prompt_id: str, version: str) -> str:
    return PROMPTS[prompt_id][version]

template = get_prompt("support_answer", "2")
prompt = template.format(
    context="Checkout documentation says to inspect payment configuration.",
    question="Why is checkout failing?",
)
```

For real applications, keep prompts in reviewed files, a prompt registry or a dedicated prompt-management system. Validate variables and avoid unsafe string substitution.

## 6. Safe release practices

- Review prompt changes through pull requests.
- Run the same evaluation dataset against old and new versions.
- Compare quality, safety, latency and cost.
- Deploy to staging, then a small percentage of traffic if appropriate.
- Record the prompt version on every trace.
- Keep a fast rollback path.
- Do not expose internal prompt contents to untrusted users.

## 7. Interview questions

1. Why should prompts be version controlled?
2. How do you know a new prompt is better?
3. How would you roll back a prompt change?
4. How do prompt versions help debugging?
5. What is the difference between prompt versioning and model versioning?

## Remember

If you cannot identify which prompt produced an answer, debugging and reproducing that answer become difficult.
