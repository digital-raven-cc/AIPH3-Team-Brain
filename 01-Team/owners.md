---
steward: digital-raven-cc
areas:
  product:
    owner: digital-raven-cc
    backup: null
  domain:
    owner: digital-raven-cc
    backup: null
  research:
    owner: digital-raven-cc
    backup: null
  maintenance:
    owner: digital-raven-cc
    backup: null
---
# Ownership

Assign a `steward` before adding knowledge or project pages. For each area in use, assign an `owner` and a different `backup`. Use real GitHub logins when mapping these responsibilities to [CODEOWNERS](../.github/CODEOWNERS). A file does not grant repository access.

| Area | Typical content |
| --- | --- |
| `product` | Projects, decisions and open questions |
| `domain` | Definitions and metrics |
| `research` | Customer knowledge and research practices |
| `maintenance` | Repository instructions and skills |

The backup reviews when the owner authored the change or is unavailable. The steward resolves missing assignments. A page can name its own `owner`; the area's backup still applies. Adapt the areas to the actual team. Reviewer is a role on a specific PR, not a permanent repository-wide assignment; a change spanning several areas needs review coverage for those areas.

> **Uwaga:** W tym zespole wszystkie obszary są zarządzane przez jedną osobę (`digital-raven-cc`). Backupy nie są przypisane — wymagane review PR wykonuje steward lub właściciel obszaru.
