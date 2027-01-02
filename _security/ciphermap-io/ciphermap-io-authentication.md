---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ciphermap-io-openapi-generated.yml
  format: yaml
  label: CipherMap Distribution API
  slug: ciphermap-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphermap-io/openapi/_ae-authored/ciphermap-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: CipherMap Authentication
name_suffix: Authentication
oauth_flows: []
overview: CipherMap declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: CipherMap
provider_slug: ciphermap-io
scheme_count: 3
schemes:
- applies_to:
  - GET /api/dl/ci-cli
  description: 'Authorization: Bearer $CIPHERMAP_LICENSE (supports Ed25519-signed CIPHERMAP-* license/trial keys and corporate cmdl1_* tokens).'
  header: Authorization
  in: header
  name: license-bearer
  scheme: bearer
  type: http
- applies_to:
  - GET /api/dl/eval-pack
  description: 7-day signed download token delivered in the verification email.
  in: query
  name: download-token
  parameter: dl_tok
  type: apiKey
- applies_to:
  - ciphermap server (self-hosted) metrics, console, reports, policy and management APIs
  description: 'Authorization: Bearer $CIPHERMAP_SERVER_TOKEN; only /healthz is public on the self-hosted server.'
  name: self-hosted-server-token
  scheme: bearer
  type: http
slug: ciphermap-io-authentication
source_filename: ciphermap-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: CipherMap authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://www.ciphermap.io/llms-full.txt\ndocs: https://www.ciphermap.io/docs\nschemes:\n- name: license-bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to:\n  - GET /api/dl/ci-cli\n  description: 'Authorization: Bearer $CIPHERMAP_LICENSE (supports Ed25519-signed CIPHERMAP-* license/trial keys and corporate cmdl1_* tokens).'\n- name: download-token\n  type: apiKey\n  in: query\n  parameter: dl_tok\n  applies_to:\n  - GET /api/dl/eval-pack\n  description: 7-day signed download token delivered in the verification email.\n- name: self-hosted-server-token\n  type: http\n  scheme: bearer\n  applies_to:\n  - ciphermap server (self-hosted) metrics, console, reports, policy and management APIs\n  description: 'Authorization: Bearer $CIPHERMAP_SERVER_TOKEN; only /healthz is public on the self-hosted server.'\nnote: GET /install.sh is unauthenticated. The local CLI\
  \ and stdio MCP server use an offline license key, not request authentication.\n"
source_yaml_url: https://artifacts.apis.io/ciphermap-io/authentication/ciphermap-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Post-Quantum Cryptography
- Security
- CBOM
- CycloneDX
- Compliance
- MCP
- CLI
- Static Analysis
- DevSecOps
---
