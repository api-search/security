---
anonymous_access: false
api_key_in: []
api_specs:
- filename: blinkvm-dev-admin-api-openapi.yml
  format: yaml
  label: BlinkVM Admin API
  slug: blinkvm-dev-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-admin-api-openapi.yml
- filename: blinkvm-dev-agent-api-openapi.yml
  format: yaml
  label: BlinkVM Agent API
  slug: blinkvm-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-agent-api-openapi.yml
- filename: blinkvm-dev-audit-api-openapi.yml
  format: yaml
  label: BlinkVM Audit API
  slug: blinkvm-dev-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-audit-api-openapi.yml
- filename: blinkvm-dev-connections-api-openapi.yml
  format: yaml
  label: BlinkVM Connections API
  slug: blinkvm-dev-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-connections-api-openapi.yml
- filename: blinkvm-dev-hosted-api-openapi.yml
  format: yaml
  label: BlinkVM Hosted API
  slug: blinkvm-dev-hosted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-hosted-api-openapi.yml
- filename: blinkvm-dev-models-api-openapi.yml
  format: yaml
  label: BlinkVM Models API
  slug: blinkvm-dev-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-models-api-openapi.yml
- filename: blinkvm-dev-openapi-json-api-openapi.yml
  format: yaml
  label: BlinkVM Openapi.json API
  slug: blinkvm-dev-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-openapi-json-api-openapi.yml
- filename: blinkvm-dev-preview-api-openapi.yml
  format: yaml
  label: BlinkVM Preview API
  slug: blinkvm-dev-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-preview-api-openapi.yml
- filename: blinkvm-dev-registries-api-openapi.yml
  format: yaml
  label: BlinkVM Registries API
  slug: blinkvm-dev-registries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-registries-api-openapi.yml
- filename: blinkvm-dev-sandboxes-api-openapi.yml
  format: yaml
  label: BlinkVM Sandboxes API
  slug: blinkvm-dev-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-sandboxes-api-openapi.yml
- filename: blinkvm-dev-secrets-api-openapi.yml
  format: yaml
  label: BlinkVM Secrets API
  slug: blinkvm-dev-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-secrets-api-openapi.yml
- filename: blinkvm-dev-sessions-api-openapi.yml
  format: yaml
  label: BlinkVM Sessions API
  slug: blinkvm-dev-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-sessions-api-openapi.yml
- filename: blinkvm-dev-sizes-api-openapi.yml
  format: yaml
  label: BlinkVM Sizes API
  slug: blinkvm-dev-sizes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-sizes-api-openapi.yml
- filename: blinkvm-dev-snapshots-api-openapi.yml
  format: yaml
  label: BlinkVM Snapshots API
  slug: blinkvm-dev-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-snapshots-api-openapi.yml
- filename: blinkvm-dev-templates-api-openapi.yml
  format: yaml
  label: BlinkVM Templates API
  slug: blinkvm-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-templates-api-openapi.yml
- filename: blinkvm-dev-tokens-api-openapi.yml
  format: yaml
  label: BlinkVM Tokens API
  slug: blinkvm-dev-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-tokens-api-openapi.yml
- filename: blinkvm-dev-usage-api-openapi.yml
  format: yaml
  label: BlinkVM Usage API
  slug: blinkvm-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-usage-api-openapi.yml
- filename: blinkvm-dev-volumes-api-openapi.yml
  format: yaml
  label: BlinkVM Volumes API
  slug: blinkvm-dev-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-volumes-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: BlinkVM Authentication
name_suffix: Authentication
oauth_flows: []
overview: BlinkVM secures its APIs with http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: BlinkVM
provider_slug: blinkvm-dev
scheme_count: 3
schemes:
- description: 'A hosted API key (odr_...): a personal key from sign-in (all scopes, 90 days) or a team key (chosen scopes: admin, read, sandbox).'
  name: hostedKey
  scheme: bearer
  sources:
  - openapi/blinkvm-dev-hosted-account-openapi.yml
  - openapi/blinkvm-dev-sandbox-openapi.yml
  type: http
- description: 'Sandbox key (prefix odr_sk_) sent as Authorization: Bearer <sandbox key> to the sandbox REST API at https://api.blinkvm.dev/v1/; created in the console (API keys, Create key, Sandbox key) or with blinkvm-agent sandbox-key; kept in BLINK_SANDBOX_API_KEY.'
  name: bearer (sandbox key)
  scheme: bearer
  sources:
  - openapi/blinkvm-dev-sandbox-openapi.yml
  - https://blinkvm.dev/docs/api-keys.md
  type: http
- description: Declared in the account API OpenAPI for sandbox-scoped calls.
  name: sandboxToken
  scheme: bearer
  sources:
  - openapi/blinkvm-dev-hosted-account-openapi.yml
  type: http
slug: blinkvm-dev-authentication
source_filename: blinkvm-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/blinkvm-dev-hosted-account-openapi.yml, openapi/blinkvm-dev-sandbox-openapi.yml\n- https://blinkvm.dev/docs/api-keys.md\n- https://blinkvm.dev/docs/api.md\nsummary:\n  types:\n  - http\nschemes:\n- name: hostedKey\n  type: http\n  scheme: bearer\n  description: 'A hosted API key (odr_...): a personal key from sign-in (all scopes, 90 days) or a team key (chosen scopes: admin, read, sandbox).'\n  sources:\n  - openapi/blinkvm-dev-hosted-account-openapi.yml\n  - openapi/blinkvm-dev-sandbox-openapi.yml\n- name: bearer (sandbox key)\n  type: http\n  scheme: bearer\n  description: 'Sandbox key (prefix odr_sk_) sent as Authorization: Bearer <sandbox key> to the sandbox REST API at https://api.blinkvm.dev/v1/;\n    created in the console (API keys, Create key, Sandbox key) or with blinkvm-agent sandbox-key; kept in BLINK_SANDBOX_API_KEY.'\n  sources:\n  - openapi/blinkvm-dev-sandbox-openapi.yml\n  - https://blinkvm.dev/docs/api-keys.md\n\
  - name: sandboxToken\n  type: http\n  scheme: bearer\n  description: Declared in the account API OpenAPI for sandbox-scoped calls.\n  sources:\n  - openapi/blinkvm-dev-hosted-account-openapi.yml\ndocs: https://blinkvm.dev/docs/api-keys/\nkey_prefixes:\n- prefix: odr_sk_\n  kind: Sandbox key\n  reaches: sandbox REST API\n- prefix: odr_\n  kind: API key\n  reaches: account and billing API, blinkvm-agent CLI\nchild_tokens:\n  operation: createChildToken\n  note: A sandbox key can mint a child token that only reaches the sandboxes it creates, or one sandbox, and expires on its own.\n  scopes:\n  - create\n  - read\n  - exec\n  - write\n  - lifecycle\n  - fork\n  - secrets\noauth: null\n"
source_yaml_url: https://artifacts.apis.io/blinkvm-dev/authentication/blinkvm-dev-authentication.yml
summary_line: http · 3 schemes
tags:
- Company
- Sandbox
- AI Agents
- GitHub Actions
- CI/CD
- Virtual Machines
- Firecracker
- MCP
- Developer Tools
- Cloud Infrastructure
---
