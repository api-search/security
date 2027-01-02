---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nozomio-oracle-api-openapi.yml
  format: yaml
  label: Nozomio Labs Oracle API
  slug: nozomio-oracle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nozomio/openapi/nozomio-oracle-api-openapi.yml
- filename: nozomio-v2-api-api-openapi.yml
  format: yaml
  label: Nozomio Labs V2 API
  slug: nozomio-v2-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nozomio/openapi/nozomio-v2-api-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nozomio Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nozomio Labs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Nozomio Labs
provider_slug: nozomio
scheme_count: 1
schemes:
- description: 'All Nia API requests require an API key passed as `Authorization: Bearer YOUR_API_KEY`. Keys are issued in the Nia dashboard (app.trynia.ai → Settings → API Keys) or programmatically via the `/v2/auth/signup`, `/v2/auth/verify`, `/v2/auth/login`, and `/v2/auth/login/verify` endpoints covered by the Agent Onboarding guide.

    '
  docs_url: https://docs.trynia.ai/api-guide
  env_var: NIA_API_KEY
  in: header
  key_prefix: nk_
  key_prefix_note: 'The documented example keys use a `nk_` prefix (e.g. `nk_your_api_key`); the SDK quickstart also shows `nia_` as a placeholder. Only the issuing dashboard confirms the live prefix.

    '
  name: Authorization
  rotation: 'Docs tell users to store keys in environment variables or a secret manager and rotate immediately if compromised, but no automated rotation API is documented.

    '
  scheme: bearer
  type: http
slug: nozomio-authentication
source_filename: nozomio-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.trynia.ai/api-guide\ndocs: https://docs.trynia.ai/sdk/authentication\nname: Nia API authentication\nschemes:\n  - type: http\n    scheme: bearer\n    name: Authorization\n    in: header\n    description: >\n      All Nia API requests require an API key passed as `Authorization: Bearer YOUR_API_KEY`.\n      Keys are issued in the Nia dashboard (app.trynia.ai → Settings → API Keys) or\n      programmatically via the `/v2/auth/signup`, `/v2/auth/verify`, `/v2/auth/login`,\n      and `/v2/auth/login/verify` endpoints covered by the Agent Onboarding guide.\n    docs_url: https://docs.trynia.ai/api-guide\n    key_prefix: nk_\n    key_prefix_note: >\n      The documented example keys use a `nk_` prefix (e.g. `nk_your_api_key`); the SDK\n      quickstart also shows `nia_` as a placeholder. Only the issuing dashboard confirms\n      the live prefix.\n    env_var: NIA_API_KEY\n    rotation: >\n      Docs tell users to store\
  \ keys in environment variables or a secret manager and\n      rotate immediately if compromised, but no automated rotation API is documented.\nnotes:\n  - \"The OpenAPI contract at openapi/nozomio-openapi.yml declares `securitySchemes: {}`; every operation lists `Authorization` as an optional header parameter rather than as a securityScheme. The real auth requirement is only declared in the docs.\"\n  - \"Signup and passwordless login use a 6-digit email verification code that is exchanged for a full-access key via `/v2/auth/verify` or `/v2/auth/login/verify`.\"\n  - \"Account creation and login endpoints accept an optional `idempotency_key` body field for safe retries.\"\n  - \"Third-party data sources (Notion, Confluence, Jira, Slack, Google Drive, X) are connected through the Nia connectors framework; each connector type carries its own `auth_method` (`api_key` or `oauth`). The caller still authenticates to Nia with the Bearer API key.\"\n"
source_yaml_url: https://artifacts.apis.io/nozomio/authentication/nozomio-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Developer Tools
- Agentic Search
- Context
- MCP
- Y Combinator
---
