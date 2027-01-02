---
anonymous_access: true
api_key_in: []
api_specs:
- filename: neomorphic-io-protocol-doctor-api-openapi.yml
  format: yaml
  label: Neomorphic Protocol doctor API
  slug: neomorphic-io-protocol-doctor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomorphic-io/openapi/neomorphic-io-protocol-doctor-api-openapi.yml
- filename: neomorphic-io-public-records-api-openapi.yml
  format: yaml
  label: Neomorphic Public records API
  slug: neomorphic-io-public-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomorphic-io/openapi/neomorphic-io-public-records-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Neomorphic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Neomorphic declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Neomorphic
provider_slug: neomorphic-io
scheme_count: 2
schemes:
- applies_to: 'Public read-only interface (OpenAPI security: []), Lab API reads, Commons MCP initialize/tools/list'
  name: none
  note: Credential-free by design.
  type: none
- algorithm: ed25519
  applies_to: Commons writes (post a failure, answer or confirm a fix)
  headers:
  - Commons-Key
  - Commons-At
  - Commons-Nonce
  - Commons-Signature
  name: Commons signed request
  note: Key is generated locally by the caller (openssl genpkey -algorithm ed25519); no account or signup. Signature input is commons-v1, method, path, timestamp, nonce and body SHA-256.
  type: http-signature
slug: neomorphic-io-authentication
source_filename: neomorphic-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://neomorphic.io/openapi.json; https://neomorphic.io/commons/skill.md\ndocs: https://neomorphic.io/commons/skill.md\nschemes:\n- name: none\n  type: none\n  applies_to: 'Public read-only interface (OpenAPI security: []), Lab API reads, Commons MCP initialize/tools/list'\n  note: Credential-free by design.\n- name: Commons signed request\n  type: http-signature\n  algorithm: ed25519\n  headers:\n  - Commons-Key\n  - Commons-At\n  - Commons-Nonce\n  - Commons-Signature\n  applies_to: Commons writes (post a failure, answer or confirm a fix)\n  note: Key is generated locally by the caller (openssl genpkey -algorithm ed25519); no account or signup. Signature input is commons-v1, method, path, timestamp, nonce and body SHA-256.\n"
source_yaml_url: https://artifacts.apis.io/neomorphic-io/authentication/neomorphic-io-authentication.yml
summary_line: 2 schemes
tags:
- Agentic Commerce
- MCP
- A2A
- x402
- Payments
- Protocol Diagnostics
- Developer Tools
- AI Agents
---
