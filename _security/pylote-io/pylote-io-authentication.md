---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pylote-io-freelance-api-api-openapi.yml
  format: yaml
  label: Pylote Freelance API
  slug: pylote-io-freelance-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pylote-io/openapi/pylote-io-freelance-api-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pylote Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pylote secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Pylote
provider_slug: pylote-io
scheme_count: 2
schemes:
- applies_to:
  - REST API /v1/me/*
  - MCP https://api-prod.pylote.io/mcp
  bearerFormat: pylk_xxx
  header: 'Authorization: Bearer pylk_xxx_xxxxxxxxxxxxxxxxxxxxxxxx'
  issuance: Pylote browser extension → Settings → Clé API (revealable and copyable on Pylote Plus; masked on free)
  key_format: pylk_{uuid}_{random} — pylk_ stable prefix, {uuid} the Pylote user UUID, {random} 48 random hex characters; ~60 characters total
  name: api-key
  revocation: Revoke without regenerating by contacting Pylote by email
  rotation: Régénérer immediately invalidates the old key and shows a new one
  scheme: bearer
  sources:
  - openapi/pylote-io-openapi.yml
  - https://docs.pylote.io/api-key/
  storage: Stored AES-256 encrypted; only a SHA-256 hash is used to validate requests
  type: http
- applies_to:
  - MCP https://api-prod.pylote.io/mcp
  description: Custom connectors (claude.ai / Desktop, ChatGPT developer mode) use OAuth with automatic dynamic client registration (leave Client ID / Secret empty). A Pylote consent page asks for the pylk_ key; the assistant receives an OAuth token, revocable and time-limited, never the key. Not declared in the OpenAPI.
  name: mcp-oauth
  sources:
  - https://docs.pylote.io/mcp/quickstart/
  type: oauth2
slug: pylote-io-authentication
source_filename: pylote-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.pylote.io/api-key/\n- https://docs.pylote.io/api/\n- https://docs.pylote.io/mcp/quickstart/\n- openapi/pylote-io-openapi.yml\ndocs: https://docs.pylote.io/api-key/\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: api-key\n  type: http\n  scheme: bearer\n  bearerFormat: pylk_xxx\n  header: 'Authorization: Bearer pylk_xxx_xxxxxxxxxxxxxxxxxxxxxxxx'\n  key_format: 'pylk_{uuid}_{random} — pylk_ stable prefix, {uuid} the Pylote user UUID, {random} 48 random hex characters; ~60 characters total'\n  issuance: Pylote browser extension → Settings → Clé API (revealable and copyable on Pylote Plus; masked on free)\n  rotation: Régénérer immediately invalidates the old key and shows a new one\n  revocation: Revoke without regenerating by contacting Pylote by email\n  storage: Stored AES-256 encrypted; only a SHA-256 hash is used to validate requests\n  applies_to: [REST API /v1/me/*, MCP https://api-prod.pylote.io/mcp]\n\
  \  sources:\n  - openapi/pylote-io-openapi.yml\n  - https://docs.pylote.io/api-key/\n- name: mcp-oauth\n  type: oauth2\n  applies_to: [MCP https://api-prod.pylote.io/mcp]\n  description: >-\n    Custom connectors (claude.ai / Desktop, ChatGPT developer mode) use OAuth with automatic dynamic client\n    registration (leave Client ID / Secret empty). A Pylote consent page asks for the pylk_ key; the assistant\n    receives an OAuth token, revocable and time-limited, never the key. Not declared in the OpenAPI.\n  sources:\n  - https://docs.pylote.io/mcp/quickstart/\nscopes_documented: false\n"
source_yaml_url: https://artifacts.apis.io/pylote-io/authentication/pylote-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Freelance
- Recruiting
- Jobs
- Browser Extension
- MCP
- AI Agents
- France
---
