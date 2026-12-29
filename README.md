# Technical Writing Samples

Original samples by Echo Frame (Elena Parker). AI assistance was used to draft these samples; they are not client work and contain no copied text.

---

## Sample 1 — API guide excerpt: Handling rate limits

When an API returns `429 Too Many Requests`, do not retry immediately. Read the `Retry-After` header if present; otherwise wait with exponential backoff (for example 1s, 2s, 4s) and add small random jitter so many clients do not retry at the same moment. Cap the number of attempts, log the final failure without credentials, and surface a clear message to the user. Idempotent requests are safe to retry; for non-idempotent requests, check whether the original operation completed before sending it again.

**Checklist**
- Respect `Retry-After`
- Back off exponentially with jitter
- Limit attempts and set a timeout
- Never log API keys or tokens

---

## Sample 2 — Tutorial excerpt: Automate a CSV cleanup in Python

**Goal:** turn a messy export into consistent rows you can trust.

1. Read the file with `csv.DictReader` so columns are named, not positional.
2. Validate required columns first and fail with a message naming what is missing.
3. Trim whitespace from headers and values; drop fully blank rows.
4. Write tests for the happy path, a missing column, and blank rows.

Validating before transforming keeps errors close to their cause and makes the script safe to rerun.

---

## Sample 3 — Security checklist for small automation scripts

- Load secrets from environment variables, never hard-code them.
- Redact tokens and passwords from logs and error messages.
- Validate filenames and reject path traversal (`../`).
- Pin dependencies and review updates before upgrading.
- Give scripts the least privilege they need; avoid running as admin/root.
- Back up data before destructive batch operations and support a dry-run mode.

---

## Services
READMEs, API documentation, tutorials, release notes, and editing for clarity. Contact: empiredistribution01@gmail.com · Morocco (remote)
