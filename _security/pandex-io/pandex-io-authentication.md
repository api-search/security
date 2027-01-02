---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: pandex-io-key-api-openapi.yml
  format: yaml
  label: Pandex Key API
  slug: pandex-io-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pandex-io/openapi/pandex-io-key-api-openapi.yml
- filename: pandex-io-law-api-openapi.yml
  format: yaml
  label: Pandex Law API
  slug: pandex-io-law-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pandex-io/openapi/pandex-io-law-api-openapi.yml
- filename: pandex-io-sources-api-openapi.yml
  format: yaml
  label: Pandex Sources API
  slug: pandex-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pandex-io/openapi/pandex-io-sources-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Pandex Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pandex secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Pandex
provider_slug: pandex-io
scheme_count: 3
schemes:
- description: A free key from https://www.pandex.io/key; every request needs one.
  name: bearer
  scheme: bearer
  sources:
  - openapi/pandex-io-openapi.yml
  type: http
- in: header
  name: header
  parameter: X-API-Key
  sources:
  - openapi/pandex-io-openapi.yml
  type: apiKey
- in: query
  name: query
  parameter: key
  sources:
  - openapi/pandex-io-openapi.yml
  type: apiKey
slug: pandex-io-authentication
source_filename: pandex-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.pandex.io/authentication/\n- openapi/pandex-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A free key from https://www.pandex.io/key; every request needs one.\n  sources:\n  - openapi/pandex-io-openapi.yml\n- name: header\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/pandex-io-openapi.yml\n- name: query\n  type: apiKey\n  in: query\n  parameter: key\n  sources:\n  - openapi/pandex-io-openapi.yml\ndocs: https://docs.pandex.io/authentication/\nnotes:\n- Every request needs a key; a free key is made at https://www.pandex.io/key.\n- 'The same key works on the HTTP API and the MCP server, as Authorization: Bearer, X-API-Key, or ?key= in the query\n  string.'\n- MCP clients that take only an address can use https://api.pandex.io/mcp/YOUR_KEY.\n- Requests from a\
  \ web page in a browser on another site are refused (403); call the API from a server.\n- Keys are 160 random bits shown once; only a SHA-256 hash is kept (https://www.pandex.io/security).\nmcp:\n  endpoint: https://api.pandex.io/mcp\n  header: 'Authorization: Bearer YOUR_KEY'\n  key_in_path: https://api.pandex.io/mcp/YOUR_KEY\n"
source_yaml_url: https://artifacts.apis.io/pandex-io/authentication/pandex-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Legal
- Legislation
- Case Law
- Legal Research
- MCP
- AI Agents
- Open Government Data
- Compliance
---
