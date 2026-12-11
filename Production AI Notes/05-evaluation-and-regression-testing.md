# 05. Evaluation Datasets and Regression Testing

## 1. Simple meaning

An evaluation dataset is a collection of representative test cases used to measure an AI application's behavior.

Regression testing means rerunning those tests after a change to check that something which worked before has not become worse.

Changes can include:
- A new prompt.
- A different model.
- New embedding model.
- Different chunk size or retriever.
- New reranker.
- Agent workflow or tool changes.

## 2. Evaluation loop

```mermaid
flowchart TD
 A[Collect representative questions] --> B[Add expected answer or evidence]
 B --> C[Run application version]
 C --> D[Score outputs]
 D --> E[Compare with baseline]
 E --> F{Release thresholds pass?}
 F -- No --> G[Inspect failures and fix]
 G --> C
 F -- Yes --> H[Approve release]
 H --> I[Monitor production]
```

## 3. What a dataset row can contain

| Field | Meaning |
|---|---|
| id | Unique test case |
| question | User input |
| expected_answer | Reference answer, if appropriate |
| expected_sources | Trusted documents that should be retrieved |
| tenant | Safe test tenant identifier |
| category | Type of question |
| risk | Low, medium or high |
| notes | Edge case or expected behavior |

Use realistic, diverse cases: common questions, ambiguous requests, missing context, outdated documents, malicious instructions and permission-boundary tests. Do not place real customer secrets in test data.

## 4. What to measure in RAG

- **Retrieval precision:** of the retrieved items, how many are relevant?
- **Retrieval recall:** of all relevant items, how many were retrieved?
- **Faithfulness / groundedness:** is the answer supported by retrieved evidence?
- **Answer relevance:** does it answer the question?
- **Citation correctness:** do citations point to evidence that supports the claim?
- **Operational metrics:** latency, cost and error rate.

For agents, also test correct tool selection, tool arguments, authorization, state transitions, stopping conditions and task completion.

## 5. Simple regression test sketch

```python
test_cases = [
    {
        "question": "What is the return window?",
        "expected_keyword": "30 days",
    },
    {
        "question": "Can I return an item without a receipt?",
        "expected_keyword": "proof of purchase",
    },
]

def test_support_answers():
    for case in test_cases:
        answer = run_support_bot(case["question"])
        assert case["expected_keyword"].lower() in answer.lower()
```

This is only a simple deterministic example. Real evaluation should use suitable references, human review or a carefully validated judge for semantic quality. Exact keyword matching alone is not enough.

## 6. Release gates

Set thresholds before running the experiment. Example:
- No critical security or tenant-isolation failures.
- No invalid structured outputs above the agreed threshold.
- Retrieval recall does not regress beyond the allowed tolerance.
- Answer faithfulness meets the product requirement.
- Latency and cost stay within budget.

A high average score must not hide a critical failure in a small but sensitive category.

## 7. Interview questions

1. What is an evaluation dataset?
2. How is regression testing different from initial evaluation?
3. How would you evaluate a RAG pipeline?
4. Why is one metric not enough?
5. How would you prevent a prompt update from silently reducing answer quality?

## Remember

Every important production change should be tested against a repeatable baseline.
