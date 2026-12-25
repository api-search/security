---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Luxor Agent Cloud Authentication
name_suffix: Authentication
oauth_flows: []
overview: Luxor Agent Cloud declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Luxor Agent Cloud
provider_slug: luxor-ai
scheme_count: 3
schemes:
- description: 'API key sent as `Authorization: Bearer <token>` (CLI reference). Keys begin with `lx_`; keys created before the Luxor rename begin with `tk_` and still work. Each key belongs to exactly one workspace, inferred from the key.'
  env_vars:
  - LUXOR_API_KEY
  - LUXOR_AUTH_TOKEN
  - TENKI_API_KEY
  key_prefixes:
  - lx_
  - tk_
  lifecycle: Created in the dashboard (optional expiration date); revocation takes effect immediately and cannot be undone.
  name: apiKeyBearer
  resolution_order: explicit token option, then LUXOR_AUTH_TOKEN, then LUXOR_API_KEY, then the earlier TENKI_* names; LUXOR_API_KEY is only used when it starts with lx_ or tk_.
  scheme: bearer
  source: https://luxor.ai/docs/sandbox/cli.md
  type: http
- description: '`luxor login` interactive browser sign-in with workspace choice; a headless mode prints the sign-in URL. `luxor login --api-key` is the documented non-interactive (CI) path.'
  name: cliBrowserSignIn
  source: https://luxor.ai/docs/sandbox/cli.md
  type: interactive
- description: Runners and Code Reviewer use their GitHub App connections instead of API keys.
  name: githubApp
  source: https://luxor.ai/docs/account/api-keys.md
  type: github-app
slug: luxor-ai-authentication
source_filename: luxor-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://luxor.ai/docs/account/api-keys.md\ndocs: https://luxor.ai/docs/account/api-keys\nsummary: Sandbox SDKs and the luxor CLI authenticate with workspace-scoped API keys (prefix lx_, legacy tk_) sent as a Bearer token to https://api.luxor.ai. The CLI also supports interactive browser sign-in. Runners and Code Reviewer use GitHub App connections instead of API keys. No OpenAPI is published, so this profile is read from the docs only.\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  description: \"API key sent as `Authorization: Bearer <token>` (CLI reference). Keys begin with `lx_`; keys created before the Luxor rename begin with `tk_` and still work. Each key belongs to exactly one workspace, inferred from the key.\"\n  key_prefixes: [lx_, tk_]\n  env_vars: [LUXOR_API_KEY, LUXOR_AUTH_TOKEN, TENKI_API_KEY]\n  resolution_order: explicit token option, then LUXOR_AUTH_TOKEN, then LUXOR_API_KEY, then the earlier\
  \ TENKI_* names; LUXOR_API_KEY is only used when it starts with lx_ or tk_.\n  lifecycle: Created in the dashboard (optional expiration date); revocation takes effect immediately and cannot be undone.\n  source: https://luxor.ai/docs/sandbox/cli.md\n- name: cliBrowserSignIn\n  type: interactive\n  description: '`luxor login` interactive browser sign-in with workspace choice; a headless mode prints the sign-in URL. `luxor login --api-key` is the documented non-interactive (CI) path.'\n  source: https://luxor.ai/docs/sandbox/cli.md\n- name: githubApp\n  type: github-app\n  description: Runners and Code Reviewer use their GitHub App connections instead of API keys.\n  source: https://luxor.ai/docs/account/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/luxor-ai/authentication/luxor-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- Sandboxes
- Cloud Infrastructure
- CI/CD
- GitHub Actions
- Code Review
- Developer Tools
- MCP
---
