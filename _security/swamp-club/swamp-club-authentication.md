---
anonymous_access: false
api_key_in: []
api_specs:
- filename: swamp-club-collectives-api-openapi.yml
  format: yaml
  label: Swamp Club Collectives API
  slug: swamp-club-collectives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swamp-club/openapi/swamp-club-collectives-api-openapi.yml
auth_types:
- http
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Swamp Club Authentication
name_suffix: Authentication
oauth_flows: []
overview: Swamp Club secures its APIs with http and apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Swamp Club
provider_slug: swamp-club
scheme_count: 3
schemes:
- description: A personal API key (`swamp_…`), from `swamp auth login` or the web console. Acts as the operative who owns it and carries all scopes implicitly. A key minted by swamp auth login expires after 90 days without use (each authenticated request extends it); keys created in the web UI do not expire.
  format: swamp_ followed by 64 letters (A-Z, a-z)
  name: personalKey
  prefix: swamp_
  scheme: bearer
  sources:
  - openapi/swamp-club-openapi.yml
  - https://swamp-club.com/manual/reference/api-key-authentication
  type: http
- description: A collective API token (`swamp_org_…`), from `swamp auth token create`. Acts as the collective itself and carries no user, so it satisfies requirements by SCOPE rather than by role. Optional expiry; scoped to one collective; maximum 25 active tokens per collective.
  format: swamp_org_ followed by 64 lowercase hex characters (32 bytes)
  name: collectiveToken
  prefix: swamp_org_
  scheme: bearer
  sources:
  - openapi/swamp-club-openapi.yml
  - https://swamp-club.com/manual/reference/api-key-authentication
  type: http
- description: Accepted for backwards compatibility and still used internally on some per-call paths (e.g. extension push, yank). When both headers are present, Authorization takes precedence. Documented, not declared in the OpenAPI.
  header: x-api-key
  in: header
  name: x-api-key
  sources:
  - https://swamp-club.com/manual/reference/api-key-authentication
  type: apiKey
slug: swamp-club-authentication
source_filename: swamp-club-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://swamp-club.com/manual/reference/api-key-authentication\ndocs: https://swamp-club.com/manual/reference/api-key-authentication\nsummary:\n  types:\n  - http\n  - apiKey\nschemes:\n- name: personalKey\n  type: http\n  scheme: bearer\n  prefix: swamp_\n  format: swamp_ followed by 64 letters (A-Z, a-z)\n  description: A personal API key (`swamp_…`), from `swamp auth login` or the web console. Acts as the operative who\n    owns it and carries all scopes implicitly. A key minted by swamp auth login expires after 90 days without use (each\n    authenticated request extends it); keys created in the web UI do not expire.\n  sources:\n  - openapi/swamp-club-openapi.yml\n  - https://swamp-club.com/manual/reference/api-key-authentication\n- name: collectiveToken\n  type: http\n  scheme: bearer\n  prefix: swamp_org_\n  format: swamp_org_ followed by 64 lowercase hex characters (32 bytes)\n  description: A collective API token (`swamp_org_…`),\
  \ from `swamp auth token create`. Acts as the collective itself and\n    carries no user, so it satisfies requirements by SCOPE rather than by role. Optional expiry; scoped to one collective;\n    maximum 25 active tokens per collective.\n  sources:\n  - openapi/swamp-club-openapi.yml\n  - https://swamp-club.com/manual/reference/api-key-authentication\n- name: x-api-key\n  type: apiKey\n  in: header\n  header: x-api-key\n  description: Accepted for backwards compatibility and still used internally on some per-call paths (e.g. extension\n    push, yank). When both headers are present, Authorization takes precedence. Documented, not declared in the OpenAPI.\n  sources:\n  - https://swamp-club.com/manual/reference/api-key-authentication\nsession_only: Membership writes (invite, remove, change role), collective create and delete accept a browser session only;\n  bearer credentials cannot drive them (https://swamp-club.com/manual/reference/collective-api).\nstorage: Keys are hashed with SHA-256\
  \ before storage; the raw key is shown only at creation.\n"
source_yaml_url: https://artifacts.apis.io/swamp-club/authentication/swamp-club-authentication.yml
summary_line: http/apiKey · 3 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Automation
- Workflows
- Developer Tools
- CLI
- Extensions
---
