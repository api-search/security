---
anonymous_access: false
api_key_in: []
api_specs:
- filename: apidly-com-account-api-openapi.yml
  format: yaml
  label: Apidly Account API
  slug: apidly-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidly-com/openapi/apidly-com-account-api-openapi.yml
- filename: apidly-com-api-keys-api-openapi.yml
  format: yaml
  label: Apidly API keys API
  slug: apidly-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidly-com/openapi/apidly-com-api-keys-api-openapi.yml
- filename: apidly-com-billing-api-openapi.yml
  format: yaml
  label: Apidly Billing API
  slug: apidly-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidly-com/openapi/apidly-com-billing-api-openapi.yml
- filename: apidly-com-catalogue-api-openapi.yml
  format: yaml
  label: Apidly Catalogue API
  slug: apidly-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidly-com/openapi/apidly-com-catalogue-api-openapi.yml
- filename: apidly-com-endpoints-api-openapi.yml
  format: yaml
  label: Apidly Endpoints API
  slug: apidly-com-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidly-com/openapi/apidly-com-endpoints-api-openapi.yml
- filename: apidly-com-groups-api-openapi.yml
  format: yaml
  label: Apidly Groups API
  slug: apidly-com-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidly-com/openapi/apidly-com-groups-api-openapi.yml
- filename: apidly-com-meta-api-openapi.yml
  format: yaml
  label: Apidly Meta API
  slug: apidly-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidly-com/openapi/apidly-com-meta-api-openapi.yml
- filename: apidly-com-registries-api-openapi.yml
  format: yaml
  label: Apidly Registries API
  slug: apidly-com-registries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidly-com/openapi/apidly-com-registries-api-openapi.yml
- filename: apidly-com-requests-api-openapi.yml
  format: yaml
  label: Apidly Requests API
  slug: apidly-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidly-com/openapi/apidly-com-requests-api-openapi.yml
- filename: apidly-com-secrets-api-openapi.yml
  format: yaml
  label: Apidly Secrets API
  slug: apidly-com-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidly-com/openapi/apidly-com-secrets-api-openapi.yml
- filename: apidly-com-servers-api-openapi.yml
  format: yaml
  label: Apidly Servers API
  slug: apidly-com-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidly-com/openapi/apidly-com-servers-api-openapi.yml
- filename: apidly-com-ssh-keys-api-openapi.yml
  format: yaml
  label: Apidly SSH keys API
  slug: apidly-com-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidly-com/openapi/apidly-com-ssh-keys-api-openapi.yml
- filename: apidly-com-storage-api-openapi.yml
  format: yaml
  label: Apidly Storage API
  slug: apidly-com-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidly-com/openapi/apidly-com-storage-api-openapi.yml
- filename: apidly-com-support-api-openapi.yml
  format: yaml
  label: Apidly Support API
  slug: apidly-com-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidly-com/openapi/apidly-com-support-api-openapi.yml
- filename: apidly-com-templates-api-openapi.yml
  format: yaml
  label: Apidly Templates API
  slug: apidly-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidly-com/openapi/apidly-com-templates-api-openapi.yml
- filename: apidly-com-webhooks-api-openapi.yml
  format: yaml
  label: Apidly Webhooks API
  slug: apidly-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidly-com/openapi/apidly-com-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Apidly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Apidly secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Apidly
provider_slug: apidly-com
scheme_count: 1
schemes:
- bearerFormat: apc_live_... (50 characters)
  description: 'An API key from the console (Settings → API keys), sent as `Authorization: Bearer apc_live_...`. Keys have one of three scopes (`read`, `servers`, `full`) and an optional per-key permission list, optional expiry, optional IP/CIDR allowlist, and an optional monthly spending limit in US cents; each operation lists the minimum scope in `x-required-scope`. A missing, malformed, revoked or expired key answers `401 unauthenticated`; a key whose scope is too low answers `403 insufficient_scope`; `403 key_limit_reached` when the key reached its monthly spending limit. Every change is recorded in the activity log with the key as the actor.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/apidly-com-openapi.json
  - https://apidly.com/docs/api-keys
  type: http
slug: apidly-com-authentication
source_filename: apidly-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://apidly.com/docs/api-keys\n- https://apidly.com/docs/api-keys-and-secrets\n- https://apidly.com/docs/tutorial-cli-and-api\ndocs: https://apidly.com/docs/api-keys\nsummary:\n  types:\n  - http\n  styles:\n  - bearer-token-static\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: 'apc_live_... (50 characters)'\n  description: >-\n    An API key from the console (Settings → API keys), sent as\n    `Authorization: Bearer apc_live_...`. Keys have one of three scopes\n    (`read`, `servers`, `full`) and an optional per-key permission list,\n    optional expiry, optional IP/CIDR allowlist, and an optional monthly\n    spending limit in US cents; each operation lists the minimum scope in\n    `x-required-scope`. A missing, malformed, revoked or expired key answers\n    `401 unauthenticated`; a key whose scope is too low answers\n    `403 insufficient_scope`; `403 key_limit_reached` when the key\
  \ reached\n    its monthly spending limit. Every change is recorded in the activity log\n    with the key as the actor.\n  sources:\n  - openapi/apidly-com-openapi.json\n  - https://apidly.com/docs/api-keys\nscope_policy:\n  model: scope-plus-permissions\n  scopes:\n    read: 'GET calls only (servers, plans, templates, usage, billing, activity). Not API keys, team invitations, roles, webhooks or secret names.'\n    servers: 'Read + request/start/stop/restart/rename/clone/delete servers; run commands; call endpoints; pause/resume groups; open/answer tickets.'\n    full: 'Everything the creator''s role allows, including deleting servers, adding credit (hosted checkout), managing SSH keys, templates and server groups.'\n  can_narrow: true\n  can_widen: false\n  widen_status: '403 key_change_widens'\nkey_properties:\n  prefix: apc_live_\n  length: 50 characters\n  shown_once: true\n  stored_as: hash-only\n  rotation:\n    endpoint: 'POST /api-keys/{id}/rotate'\n    grace_minutes_range: '0\
  \ to 1440'\n    cli: 'apidly api-keys rotate ID --grace 1h'\n  cidr_allowlist: true\n  per_key_spending_limit:\n    endpoint: 'PUT /api-keys/{id}/spending-limit'\n    unit: cents (whole US cents) or null to remove\n    requires_scope: full\n    scoped: the key itself cannot change its own or another key's limit if it carries one\n  org_cap: 20 keys per organization\n  audit: >-\n    The activity log records every change with the key as the actor; `GET /me`\n    returns `key.permissions`, `key.monthlyLimitMicros`, `key.monthToDateMicros`\n    with any scope.\nsign_in_options:\n  users:\n  - email+password\n  - Google OAuth sign-in (console)\n  - GitHub OAuth sign-in (console)\n  mfa:\n    types: [TOTP authenticator app, backup codes]\n    org_can_require: true\n    evidence: https://apidly.com/docs/security\nlimits_on_http:\n  https_required: true\n  http_exceptions:\n  - localhost\n  - '*.localhost'\n  - 127.x.x.x\n  - '[::1]'\n  evidence: 'The SDKs, the CLI, the MCP server and the Terraform\
  \ provider refuse to send an API key over plain `http://` (https://apidly.com/docs/sdks)'\n"
source_yaml_url: https://artifacts.apis.io/apidly-com/authentication/apidly-com-authentication.yml
summary_line: http · 1 scheme
tags:
- GPU
- Artificial Intelligence
- Inference
- Serverless
- GPU Hosting
- MCP
- Developer Platform
- Compute
---
