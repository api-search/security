---
anonymous_access: false
api_key_in: []
api_specs:
- filename: curbi-io-check-api-openapi.yml
  format: yaml
  label: Curbi Check API
  slug: curbi-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbi-io/openapi/curbi-io-check-api-openapi.yml
- filename: curbi-io-budget-api-openapi.yml
  format: yaml
  label: Curbi Budget API
  slug: curbi-io-budget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbi-io/openapi/curbi-io-budget-api-openapi.yml
- filename: curbi-io-check-records-api-openapi.yml
  format: yaml
  label: Curbi Check Records API
  slug: curbi-io-check-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbi-io/openapi/curbi-io-check-records-api-openapi.yml
- filename: curbi-io-usage-api-openapi.yml
  format: yaml
  label: Curbi Usage API
  slug: curbi-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbi-io/openapi/curbi-io-usage-api-openapi.yml
- filename: curbi-io-well-known-api-openapi.yml
  format: yaml
  label: Curbi .well Known API
  slug: curbi-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbi-io/openapi/curbi-io-well-known-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Curbi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Curbi secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Curbi
provider_slug: curbi-io
scheme_count: 2
schemes:
- applies_to:
  - GET /v1/usage
  - POST /v1/budget
  - GET /v1/check-records
  - POST /v1/check (managed metered)
  description: Optional for public rate-limited checks; required for managed metered access.
  header: 'Authorization: Bearer <key>'
  issuance: Private API key issued after Curbi verifies the current Stripe subscription; revealed once after checkout (https://curbi.io/pricing/).
  name: ManagedApiKey
  scheme: bearer
  sources:
  - openapi/curbi-io-check-api-openapi.yml
  - https://curbi.io/llms.txt
  type: http
- description: GET, POST https://curbi.io/api/v1/projects (private policies) require a verified developer session (account sign-in).
  name: Developer session
  sources:
  - https://curbi.io/api/
  type: session
slug: curbi-io-authentication
source_filename: curbi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/curbi-io-check-api-openapi.yml\n- https://curbi.io/llms.txt\n- https://curbi.io/api/\ndocs: https://curbi.io/connect/api-key/\nsummary:\n  types:\n  - http\n  anonymous_access: Public rate-limited checks (POST /v1/check) and the public MCP tools need no key.\nschemes:\n- name: ManagedApiKey\n  type: http\n  scheme: bearer\n  description: Optional for public rate-limited checks; required for managed metered access.\n  header: 'Authorization: Bearer <key>'\n  applies_to:\n  - GET /v1/usage\n  - POST /v1/budget\n  - GET /v1/check-records\n  - POST /v1/check (managed metered)\n  issuance: Private API key issued after Curbi verifies the current Stripe subscription; revealed once after checkout (https://curbi.io/pricing/).\n  sources:\n  - openapi/curbi-io-check-api-openapi.yml\n  - https://curbi.io/llms.txt\n- name: Developer session\n  type: session\n  description: GET, POST https://curbi.io/api/v1/projects (private\
  \ policies) require a verified developer session (account sign-in).\n  sources:\n  - https://curbi.io/api/\nmcp:\n  endpoint: https://api.curbi.io/mcp\n  auth: none\n  note: Read-only public preview; no credentials required.\n"
source_yaml_url: https://artifacts.apis.io/curbi-io/authentication/curbi-io-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- AI Agents
- Policy Checks
- Guardrails
- Verification
- MCP
- Developer Tools
- Receipts
---
