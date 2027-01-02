---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: gecko-security-applications-api-openapi.yml
  format: yaml
  label: Gecko Security Applications API
  slug: gecko-security-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-applications-api-openapi.yml
- filename: gecko-security-integrations-api-openapi.yml
  format: yaml
  label: Gecko Security Integrations API
  slug: gecko-security-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-integrations-api-openapi.yml
- filename: gecko-security-releases-api-openapi.yml
  format: yaml
  label: Gecko Security Releases API
  slug: gecko-security-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-releases-api-openapi.yml
- filename: gecko-security-repositories-api-openapi.yml
  format: yaml
  label: Gecko Security Repositories API
  slug: gecko-security-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-repositories-api-openapi.yml
- filename: gecko-security-scans-api-openapi.yml
  format: yaml
  label: Gecko Security Scans API
  slug: gecko-security-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-scans-api-openapi.yml
- filename: gecko-security-schedules-api-openapi.yml
  format: yaml
  label: Gecko Security Schedules API
  slug: gecko-security-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-schedules-api-openapi.yml
- filename: gecko-security-vulnerabilities-api-openapi.yml
  format: yaml
  label: Gecko Security Vulnerabilities API
  slug: gecko-security-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-vulnerabilities-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Gecko Security Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gecko Security secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Gecko Security
provider_slug: gecko-security
scheme_count: 2
schemes:
- description: 'Gecko API key sent as X-API-Key: gk_… (equivalent to the Bearer form).'
  in: header
  name: ApiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/gecko-security-openapi.yml
  - https://www.gecko.security/docs/api-reference/introduction
  type: apiKey
- description: 'The same API key sent as Authorization: Bearer gk_….'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/gecko-security-openapi.yml
  - https://www.gecko.security/docs/api-reference/introduction
  type: http
slug: gecko-security-authentication
source_filename: gecko-security-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://www.gecko.security/docs/api-reference/introduction\ndocs: https://www.gecko.security/docs/admin/api-keys\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: \"Gecko API key sent as X-API-Key: gk_… (equivalent to the Bearer form).\"\n  sources:\n  - openapi/gecko-security-openapi.yml\n  - https://www.gecko.security/docs/api-reference/introduction\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: \"The same API key sent as Authorization: Bearer gk_….\"\n  sources:\n  - openapi/gecko-security-openapi.yml\n  - https://www.gecko.security/docs/api-reference/introduction\nkey_format:\n  prefix: gk_\n  note: Keys start with `gk_` and are shown in full only once, at creation; afterward only a masked preview is shown.\nkey_types:\n- name: personal API key\n  description: Acts as the creating\
  \ user, with their role and the repositories they can see. Stops working if the user leaves the team.\n- name: service account token\n  description: Belongs to the team, carries its own role, and sees every repository in the team. Recommended for CI and shared automation.\n  docs: https://www.gecko.security/docs/admin/service-accounts\nexpiration:\n  options_days: [7, 30, 90, 365]\n  note: Every token expires; Gecko rejects an expired key with 401 (authentication_error). Gecko doesn't send expiry reminders for API keys.\nauthorization:\n  model: Every request is checked against the key owner's current role permissions (for example scans.read to list scans, scans.run to trigger one). Roles are Admin, Manager, Member and Read Only.\n  docs: https://www.gecko.security/docs/teams-permissions\nplan_gating: API keys are available on Pro and Enterprise plans; a team without API access receives 403 tier_required.\nmcp_auth:\n  endpoint: https://app.gecko.security/api/mcp\n  methods:\n  - OAuth\
  \ with PKCE (dynamic client registration; the connection can be capped at a lower role than the user's)\n  - Gecko API key as a bearer header\n  docs: https://www.gecko.security/docs/ai-tools/overview\n  note: OAuth is documented only for the MCP server; the v1 REST API's OpenAPI declares API key / bearer schemes only.\n"
source_yaml_url: https://artifacts.apis.io/gecko-security/authentication/gecko-security-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Application Security
- Artificial Intelligence
- Code Scanning
- Vulnerability Management
- DevSecOps
- Security
---
