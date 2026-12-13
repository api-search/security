---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: superserve-ai-activity-api-openapi.yml
  format: yaml
  label: Superserve Activity API
  slug: superserve-ai-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-activity-api-openapi.yml
- filename: superserve-ai-billing-api-openapi.yml
  format: yaml
  label: Superserve Billing API
  slug: superserve-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-billing-api-openapi.yml
- filename: superserve-ai-exec-api-openapi.yml
  format: yaml
  label: Superserve Exec API
  slug: superserve-ai-exec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-exec-api-openapi.yml
- filename: superserve-ai-files-api-openapi.yml
  format: yaml
  label: Superserve Files API
  slug: superserve-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-files-api-openapi.yml
- filename: superserve-ai-rbac-api-openapi.yml
  format: yaml
  label: Superserve RBAC API
  slug: superserve-ai-rbac-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-rbac-api-openapi.yml
- filename: superserve-ai-sandboxes-api-openapi.yml
  format: yaml
  label: Superserve Sandboxes API
  slug: superserve-ai-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-sandboxes-api-openapi.yml
- filename: superserve-ai-secrets-api-openapi.yml
  format: yaml
  label: Superserve Secrets API
  slug: superserve-ai-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-secrets-api-openapi.yml
- filename: superserve-ai-snapshots-api-openapi.yml
  format: yaml
  label: Superserve Snapshots API
  slug: superserve-ai-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-snapshots-api-openapi.yml
- filename: superserve-ai-system-api-openapi.yml
  format: yaml
  label: Superserve System API
  slug: superserve-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-system-api-openapi.yml
- filename: superserve-ai-templates-api-openapi.yml
  format: yaml
  label: Superserve Templates API
  slug: superserve-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-templates-api-openapi.yml
- filename: superserve-ai-volume-attachments-api-openapi.yml
  format: yaml
  label: Superserve Volume Attachments API
  slug: superserve-ai-volume-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-volume-attachments-api-openapi.yml
- filename: superserve-ai-volumes-api-openapi.yml
  format: yaml
  label: Superserve Volumes API
  slug: superserve-ai-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-volumes-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Superserve Authentication
name_suffix: Authentication
oauth_flows: []
overview: Superserve secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Superserve
provider_slug: superserve-ai
scheme_count: 3
schemes:
- in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/superserve-ai-openapi.yml
  type: apiKey
- description: Server-only Ed25519 JWT binding the authenticated actor and team to the exact Checkout intent.
  in: header
  name: promotionAccountAssertion
  parameter: X-Promotion-Account-Assertion
  sources:
  - openapi/superserve-ai-openapi.yml
  type: apiKey
- description: Per-sandbox token returned by create, resume, and activate. Grants access to a single sandbox's files and commands. Distinct from the team `X-API-Key`.
  in: header
  name: accessToken
  parameter: X-Access-Token
  sources:
  - openapi/superserve-ai-openapi.yml
  type: apiKey
slug: superserve-ai-authentication
source_filename: superserve-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://docs.superserve.ai/api-key.md\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/superserve-ai-openapi.yml\n- name: promotionAccountAssertion\n  type: apiKey\n  in: header\n  parameter: X-Promotion-Account-Assertion\n  description: Server-only Ed25519 JWT binding the authenticated actor and team to the exact Checkout intent.\n  sources:\n  - openapi/superserve-ai-openapi.yml\n- name: accessToken\n  type: apiKey\n  in: header\n  parameter: X-Access-Token\n  description: Per-sandbox token returned by create, resume, and activate. Grants access to a single sandbox's files and commands.\n    Distinct from the team `X-API-Key`.\n  sources:\n  - openapi/superserve-ai-openapi.yml\ndocs: https://docs.superserve.ai/api-key.md\nkey_format:\n  prefix: ss_live_\n  form: ss_live_<region>_<random>\n  note: Keys are prefixed\
  \ with `ss_live_` and scoped to a single team.\nregions:\n- key_prefix: ss_live_use_\n  api_url: https://api.superserve.ai\n- key_prefix: ss_live_usw_\n  api_url: https://api-usw.superserve.ai\nerrors:\n- status: 401\n  code: auth_failed\n  meaning: A missing or invalid key\n- status: 401\n  code: wrong_region\n  meaning: A request to another region's URL\nsandbox_host_auth: Commands and files (/exec, /exec/stream, /files) run on the sandbox host (sandbox.superserve.ai or usw-sandbox.superserve.ai)\n  and take the per-sandbox X-Access-Token header, returned as access_token by create, get, resume and activate.\nrevocation: Revoke a key from its row menu on the console API Keys page; revocation is permanent.\nenv_var: SUPERSERVE_API_KEY\npermissions_note: The spec names team RBAC permissions (billing:read, billing:write, roles:write, settings:write, users:read,\n  users:write) on some operations; these are role permissions, not OAuth scopes. No OAuth is documented.\n"
source_yaml_url: https://artifacts.apis.io/superserve-ai/authentication/superserve-ai-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Company
- AI Agents
- Sandbox
- Virtual Machines
- Code Execution
- Developer Tools
- MCP
- Cloud Infrastructure
---
