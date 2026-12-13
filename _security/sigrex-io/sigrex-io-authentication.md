---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sigrex-io-openapi-generated.yml
  format: yaml
  label: Sigrex API
  slug: sigrex-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigrex-io/openapi/_ae-authored/sigrex-io-openapi-generated.yml
auth_types: []
description: Sigrex API uses three API‑key based authentication headers.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Sigrex Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sigrex declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Sigrex
provider_slug: sigrex-io
scheme_count: 3
schemes:
- evidence: '"name":"api-key","description":"Your public API key"'
  header: api-key
  location: header
  name: api-key
  type: apiKey
- evidence: '"name":"signature","description":"HMAC SHA256 or ML-DSA44 signature of the request"'
  header: signature
  location: header
  name: signature
  type: apiKey
- evidence: '"name":"timestamp","description":"Unix timestamp used for request signing"'
  header: timestamp
  location: header
  name: timestamp
  type: apiKey
slug: sigrex-io-authentication
source_filename: sigrex-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.sigrex.io/cex-signal-bot/exchange-api-key.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.sigrex.io/cex-signal-bot/exchange-api-key.md\nsources:\n- https://docs.sigrex.io/cex-signal-bot/exchange-api-key.md\n- https://docs.sigrex.io/api-reference/reference/api-keys.md\n- https://docs.sigrex.io/api-reference/reference/api-keys/llm-api-keys.md\n- https://docs.sigrex.io/api-reference/reference/api-keys/exchange-api-keys.md\ndescription: Sigrex API uses three API‑key based authentication headers.\nschemes:\n- type: apiKey\n  name: api-key\n  evidence: '\"name\":\"api-key\",\"description\":\"Your public API key\"'\n  location: header\n  header: api-key\n- type: apiKey\n  name: signature\n  evidence: '\"name\":\"signature\",\"description\":\"HMAC SHA256 or ML-DSA44 signature of the request\"'\n  location: header\n  header: signature\n- type: apiKey\n  name: timestamp\n  evidence: '\"name\":\"timestamp\",\"description\":\"Unix timestamp used for request signing\"\
  '\n  location: header\n  header: timestamp\ndocs: https://docs.sigrex.io/cex-signal-bot/exchange-api-key.md\n"
source_yaml_url: https://artifacts.apis.io/sigrex-io/authentication/sigrex-io-authentication.yml
summary_line: 3 schemes
tags:
- Trading
- Automation
- Artificial Intelligence
- JavaScript
- Cryptocurrency
---
