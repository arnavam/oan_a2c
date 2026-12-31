---
id: oan-backend-rules
name: OAN backend rules
paths:
  - "oan_a2c/**"
exclude:
  - "oan_a2c/tests/**"
---
Review against these OAN rules and flag every breach on the exact line.

1. No hardcoded role names in backend checks. Gate APIs with read or write permission on the real DocType that holds the data (for example `frappe.has_permission("A2C Lead", "read")`), never `"Helpdesk" in frappe.get_roles()`.
2. Never add a placeholder DocType just to carry a permission.
3. No hardcoded status names or status lists. Decide whether a status is terminal with the existing helpers (`terminal_lead_statuses()`, `terminal_states()`) or by checking whether an active record is linked.
4. User type comes from the OAN IAM service id. Never add a `user_type` field or column.
5. Access rules outside Frappe DocType permissions must be derived from source-of-truth records and delivered through the same permission contract the UIs already use. No one-off checks.
6. Registry intake: the registry is the single source of truth for form fields, prefill and validation. Do not duplicate or hardcode registry form fields or rules here.
7. Errors returned to clients use the existing API error codes (for example `PERMISSION_DENIED` for `frappe.PermissionError`). Do not invent new codes for existing cases.
8. Every user-facing string goes through `_()`.
9. Schema or data changes need a patch listed in `patches.txt`. Data on dev and QA is test data, so no compatibility shims for old test data are needed.
10. Public API changes must update `openapi/openapi_v1.yaml` and the APISIX config in the same PR.
