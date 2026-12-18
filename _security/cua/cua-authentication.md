---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Cua Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cua declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Cua
provider_slug: cua
scheme_count: 4
schemes:
- applies_to:
  - Cua account
  - relay (https://relay.cua.ai)
  - Spaces API (https://api.cua.ai)
  client_id: cua-cli
  description: One sign-in covers the CLI, the SDK, `cua daemon` and the Cua Spaces app, which share one credential store. Tokens refresh automatically and are never printed; the stored refresh token keeps minting access tokens until revoked with `cua auth logout`.
  flows:
  - 'authorization code with PKCE (loopback redirect): cua auth login'
  - 'device code: cua auth login --remote'
  issuer: https://auth.cua.ai/realms/cyclops-cs
  name: cua-account-oidc
  type: openIdConnect
- applies_to:
  - cua.env.v1 (cua-spacesd
  - TCP 3211)
  description: Direct connections to a sandbox's cua-spacesd use the sandbox's env token (SDK connect_url(URL, token, ...)); a missing or wrong token or ticket raises Unauthenticated ("Pass the sandbox's env token, or run cua auth login again").
  name: sandbox-env-token
  type: bearer-token
- applies_to:
  - cua.daemon.v1
  description: CLI flag --daemon-token <token> authenticates to a cua daemon at --daemon <addr>.
  name: daemon-token
  type: token
- description: Local sandboxes need no sign-in.
  name: none-local
  type: none
slug: cua-authentication
source_filename: cua-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: searched\nsource:\n- https://cua.ai/docs/cua-cli/guides/authentication.md\n- https://cua.ai/docs/cua-sdk/reference/auth.md\n- https://cua.ai/docs/cua-sdk/reference/errors.md\ndocs: https://cua.ai/docs/cua-cli/guides/authentication\nschemes:\n- name: cua-account-oidc\n  type: openIdConnect\n  issuer: https://auth.cua.ai/realms/cyclops-cs\n  client_id: cua-cli\n  flows: ['authorization code with PKCE (loopback redirect): cua auth login', 'device code: cua auth login --remote']\n  description: One sign-in covers the CLI, the SDK, `cua daemon` and the Cua Spaces app, which share one credential store. Tokens refresh automatically and are never printed; the stored refresh token keeps minting access tokens until revoked with `cua auth logout`.\n  applies_to: [Cua account, relay (https://relay.cua.ai), Spaces API (https://api.cua.ai)]\n- name: sandbox-env-token\n  type: bearer-token\n  description: Direct connections to a sandbox's cua-spacesd use the\
  \ sandbox's env token (SDK connect_url(URL, token, ...)); a missing or wrong token or ticket raises Unauthenticated (\"Pass the sandbox's env token, or run cua auth login again\").\n  applies_to: [cua.env.v1 (cua-spacesd, TCP 3211)]\n- name: daemon-token\n  type: token\n  description: CLI flag --daemon-token <token> authenticates to a cua daemon at --daemon <addr>.\n  applies_to: [cua.daemon.v1]\n- name: none-local\n  type: none\n  description: Local sandboxes need no sign-in.\ncredential_storage:\n- {platform: 'macOS, builds signed by Cua', store: 'Keychain, service ai.cua.session, account cua-cli'}\n- {platform: 'macOS, builds from source', store: '~/.cua/credentials.json, mode 600'}\n- {platform: Windows, store: 'Credential Manager (falls back to current-user DPAPI under ~/.cua/dpapi/)'}\n- {platform: Linux, store: '~/.cua/credentials.json, mode 600'}\nnote: No OAuth scopes are documented. The account/token endpoints were not called (probe-safety rules); this profile is from the docs\
  \ only.\n"
source_yaml_url: https://artifacts.apis.io/cua/authentication/cua-authentication.yml
summary_line: 4 schemes
tags:
- Company
- AI Agents
- Computer Use
- Virtualization
- Open Source
- Developer Tools
- Infrastructure
---
