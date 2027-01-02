---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pretzel-ai-openapi-generated.yml
  format: yaml
  label: Cord API
  slug: cord-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pretzel-ai/openapi/_ae-authored/pretzel-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pretzel AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pretzel AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pretzel AI
provider_slug: pretzel-ai
scheme_count: 1
schemes:
- credentials:
  - issued: Created in Settings > Cord API
    kind: api-key
    lifetime: Long-lived
    note: API keys are shown once at creation and stored as a hash. If you lose a key, create a new one.
    prefix: cord_sk_
    scope: All or selected repositories in the organization
  - issued: Minted by `cord auth login` from the browser
    kind: cli-login-token
    prefix: cord_cli_
    scope: Same-account scope as the Cord user
  description: All /api/v1 endpoints accept the same bearer token header, regardless of whether you authenticate with an API key or a CLI login token.
  header: Authorization
  in: header
  name: bearerAuth
  scheme: bearer
  type: http
slug: pretzel-ai-authentication
source_filename: pretzel-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Cord API authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://docs.runcord.com/reference/api\ndocs: https://docs.runcord.com/reference/api\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: All /api/v1 endpoints accept the same bearer token header, regardless of whether you authenticate with an API key or a CLI login token.\n  credentials:\n  - kind: api-key\n    prefix: cord_sk_\n    issued: Created in Settings > Cord API\n    lifetime: Long-lived\n    scope: All or selected repositories in the organization\n    note: API keys are shown once at creation and stored as a hash. If you lose a key, create a new one.\n  - kind: cli-login-token\n    prefix: cord_cli_\n    issued: Minted by `cord auth login` from the browser\n    scope: Same-account scope as the Cord user\noauth2: false\nweb_sign_in: GitHub, Google, and/or email sign-in (web app; session tokens managed by Better Auth with\
  \ automatic expiry)\n"
source_yaml_url: https://artifacts.apis.io/pretzel-ai/authentication/pretzel-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Coding Agents
- Developer Tools
- Sandbox
- Cloud Development Environments
- Pull Requests
- CLI
---
