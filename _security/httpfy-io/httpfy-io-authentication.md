---
anonymous_access: true
api_key_in: []
api_specs:
- filename: httpfy-io-openapi-generated.yml
  format: yaml
  label: HTTPfy API
  slug: httpfy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/httpfy-io/openapi/_ae-authored/httpfy-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: HTTPfy Authentication
name_suffix: Authentication
oauth_flows: []
overview: HTTPfy declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: HTTPfy
provider_slug: httpfy-io
scheme_count: 2
schemes:
- applies_to: HTTPfy API (/v1)
  format: 'Authorization: Bearer htf_...'
  header: Authorization
  key_prefix: htf_
  name: bearer
  notes: Create an account at /account/signup; new accounts are activated by hand after emailing info@httpfy.io with the intended use. Keys are created and revoked at /account, shown once and stored only as a hash; each key may have an expiry date and a monthly credit cap.
  scheme: bearer
  type: http
- applies_to: HTTPfy MCP server (https://httpfy.io/mcp)
  name: none
  notes: MCP server (Streamable HTTP, no authentication) per https://httpfy.io/llms.txt; confirmed by an unauthenticated initialize returning 200.
  type: none
slug: httpfy-io-authentication
source_filename: httpfy-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://httpfy.io/api\ndocs: https://httpfy.io/api\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer htf_...'\n  key_prefix: htf_\n  applies_to: HTTPfy API (/v1)\n  notes: Create an account at /account/signup; new accounts are activated by hand after emailing info@httpfy.io with the intended use. Keys are created and revoked at /account, shown once and stored only as a hash; each key may have an expiry date and a monthly credit cap.\n- name: none\n  type: none\n  applies_to: HTTPfy MCP server (https://httpfy.io/mcp)\n  notes: MCP server (Streamable HTTP, no authentication) per https://httpfy.io/llms.txt; confirmed by an unauthenticated initialize returning 200.\nunauthenticated_endpoints:\n- GET /v1/status\n- GET /v1/tools\nobserved:\n  url: https://httpfy.io/v1/ranges\n  status: 401\n  body:\n    error:\n      code: missing_key\n      message: 'Send your API\
  \ key as \"Authorization: Bearer htf_...\". Create one at /account.'\n"
source_yaml_url: https://artifacts.apis.io/httpfy-io/authentication/httpfy-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- DNS
- Network Diagnostics
- Email Authentication
- TLS
- IP Intelligence
- WHOIS
- MCP
- DevOps
- Security
---
