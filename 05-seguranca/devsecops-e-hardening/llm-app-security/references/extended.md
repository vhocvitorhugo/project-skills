# Conteúdo modularizado

    "search_knowledge_base": {
        "description": "Search internal docs",
        "max_results": 5,
        "allowed_namespaces": ["public", "support"],
    },
    "create_ticket": {
        "description": "Open a support ticket",
        "required_fields": ["subject", "body"],
        "forbidden_fields": ["priority"],  # user cannot set priority
    },
}

def validate_tool_call(tool_name: str, params: dict) -> tuple[bool, str]:
    if tool_name not in ALLOWED_TOOLS:
        return False, f"tool_not_allowed: {tool_name}"
    spec = ALLOWED_TOOLS[tool_name]
    if not isinstance(params, dict):
        return False, "invalid_parameters"
    for key in spec.get("required_fields", []):
        if not isinstance(params.get(key), str) or not params[key].strip():
            return False, "missing_or_invalid_field"
    allowed = {"query", "namespace", "max_results"} if tool_name == "search_knowledge_base" else {"subject", "body"}
    if set(params) - allowed:
        return False, "unknown_fields"
    if tool_name == "search_knowledge_base":
        if params.get("namespace") not in spec["allowed_namespaces"]:
            return False, "namespace_not_allowed"
        limit = params.get("max_results", 5)
        if type(limit) is not int or not 1 <= limit <= spec["max_results"]:
            return False, "invalid_limit"
    for key in params:
        if key in spec.get("forbidden_fields", []):
            return False, f"forbidden_field: {key}"
    return True, "ok"
```

---

## Output Safety

Every LLM response must be filtered before it reaches the user. The three concerns are PII leakage, toxic content, and unsafe formatting (e.g., executable code or markdown injection).

### PII Scrubbing with Microsoft Presidio

```python
from presidio_analyzer import AnalyzerEngine
from presidio_anonymizer import AnonymizerEngine
from presidio_anonymizer.entities import OperatorConfig

analyzer = AnalyzerEngine()
anonymizer = AnonymizerEngine()

def scrub_pii(text: str, language: str = "en") -> str:
    """Detect and redact PII from LLM output."""
    results = analyzer.analyze(
        text=text,
        language=language,
        entities=[
            "PERSON", "EMAIL_ADDRESS", "PHONE_NUMBER",
            "CREDIT_CARD", "US_SSN", "IP_ADDRESS",
            "IBAN_CODE", "US_BANK_NUMBER",
        ],
    )
    anonymized = anonymizer.anonymize(
        text=text,
        analyzer_results=results,
        operators={
            "DEFAULT": OperatorConfig("replace", {"new_value": "[REDACTED]"}),
            "PERSON": OperatorConfig("replace", {"new_value": "[NAME]"}),
            "EMAIL_ADDRESS": OperatorConfig("replace", {"new_value": "[EMAIL]"}),
        },
    )
    return anonymized.text
```

### Lightweight PII Regex Fallback (No Dependencies)

```python
import re

PII_PATTERNS = {
    "ssn": re.compile(r"\b\d{3}-\d{2}-\d{4}\b"),
    "credit_card": re.compile(r"\b(?:\d[ -]*?){13,19}\b"),
    "email": re.compile(r"\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b"),
    "phone_us": re.compile(r"\b(?:\+1[-.\s]?)?\(?\d{3}\)?[-.\s]?\d{3}[-.\s]?\d{4}\b"),
    "ip_address": re.compile(r"\b(?:\d{1,3}\.){3}\d{1,3}\b"),
}

def scrub_pii_regex(text: str) -> str:
    for label, pattern in PII_PATTERNS.items():
        text = pattern.sub(f"[{label.upper()}_REDACTED]", text)
    return text
```

### Toxicity Detection with a Classifier

```python
from transformers import pipeline

toxicity_clf = pipeline(
    "text-classification",
    model="unitary/toxic-bert",
    truncation=True,
    max_length=512,
)

def check_toxicity(text: str, threshold: float = 0.7) -> dict:
    result = toxicity_clf(text)[0]
    is_toxic = result["label"] == "toxic" and result["score"] >= threshold
    return {"toxic": is_toxic, "score": result["score"], "label": result["label"]}
```

### Full Output Pipeline

PII detection and toxicity classifiers are probabilistic and can miss content, especially truncated text or unsupported languages. They do not sanitize HTML/Markdown, prevent XSS/SSRF, validate code/SQL or enforce tenant authorization. Render safely with context-specific escaping, safe links and parameterized operations; never execute output by default. Pin classifier revision, inspect all labels, validate thresholds on relevant data and bound input size. External moderation requires approved data sharing, timeouts and an explicit outage policy.

```python
async def safe_output(raw_response: str) -> dict:
    toxicity = check_toxicity(raw_response)
    if toxicity["toxic"]:
        return {
            "text": "I'm sorry, I can't provide that response.",
            "filtered": True,
            "reason": "toxicity",
        }

    cleaned = scrub_pii(raw_response)
    return {"text": cleaned, "filtered": cleaned != raw_response, "reason": "ok"}
```

---


## Contents

- [Secure RAG Pipeline](references/details.md)
- [Tenant Isolation](references/details.md)
- [Rate Limiting](references/details.md)
- [Monitoring and Alerting](references/details.md)
- [Compliance](references/details.md)
- [Baseline Security Checklist](references/details.md)
- [Related Skills](references/details.md)

## When to Use

Apply this skill whenever you are building or operating:

- **Customer-facing chatbots** -- support bots, sales assistants, or any conversational UI backed by an LLM.
- **RAG-augmented applications** -- internal knowledge bases, document Q&A, or code assistants that retrieve context from a vector store before generating a response.
- **AI features inside SaaS products** -- summarization, auto-complete, content generation, or classification endpoints exposed to end users.
- **Internal copilots** -- developer tools, HR bots, or finance assistants that handle sensitive corporate data.
- **Multi-tenant platforms** -- any system where multiple customers share the same LLM infrastructure.

If your application sends user-controlled text to an LLM and returns the result, every section below applies.

---

## Limitations

- Apply guidance only within authorized scope; test destructive steps in non-production first.
- Docs-only import: upstream scripts and templates not bundled.

### Example

```bash
# Read-only first: inventory before any active step.
command -v YOUR_REVIEWED_TOOL
# Replace placeholder with an installed tool; inspect its documented help.
```

> Adapted from [BagelHole/DevOps-Security-Agent-Skills](https://github.com/BagelHole/DevOps-Security-Agent-Skills) (MIT); frontmatter, When to Use/Limitations, and safety boundaries added for upstream compliance. Docs-only import: helper scripts and templates not bundled.
