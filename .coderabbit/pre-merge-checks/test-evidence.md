---
id: test-evidence
name: Test evidence
mode: warning
report: platform
---
Fail when the pull request description has no evidence that the change was tested.

- API changes (files under `oan_a2c/api/**`, DocType JSON, or `openapi/**`) need a Postman result or response sample for each changed endpoint, showing the new or changed fields.
- Patches (`oan_a2c/patches/**`) need a note that the patch ran on dev, with its output.
- Permission or role changes need a note on which user type was tested and what it could and could not do.

Pass when the description contains this evidence as text, code blocks or attached images, or when the pull request only changes docs, tests or Postman collections.
