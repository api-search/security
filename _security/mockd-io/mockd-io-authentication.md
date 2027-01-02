---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mockd-io-openapi-generated.yml
  format: yaml
  label: Mockd Admin API
  slug: mockd-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mockd-io/openapi/_ae-authored/mockd-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Mockd Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mockd declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Mockd
provider_slug: mockd-io
scheme_count: 3
schemes:
- description: Auto-generated on first start and stored at ~/.local/share/mockd/admin-api-key
  in: header
  name: X-API-Key
  type: apiKey
- description: 'The same admin API key sent as Authorization: Bearer'
  scheme: bearer
  type: http
- description: The same key as a query parameter
  in: query
  name: api_key
  type: apiKey
slug: mockd-io-authentication
source_filename: mockd-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Mockd authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.mockd.io/reference/admin-api/\ndocs: https://docs.mockd.io/reference/admin-api/\nschemes:\n- type: apiKey\n  in: header\n  name: X-API-Key\n  description: Auto-generated on first start and stored at ~/.local/share/mockd/admin-api-key\n- type: http\n  scheme: bearer\n  description: 'The same admin API key sent as Authorization: Bearer'\n- type: apiKey\n  in: query\n  name: api_key\n  description: The same key as a query parameter\nunauthenticated:\n- GET /health\n- GET /metrics\ndisable: mockd serve --no-auth (local development or CI)\n"
source_yaml_url: https://artifacts.apis.io/mockd-io/authentication/mockd-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- API Mocking
- Mock Servers
- Testing
- Open Source
- MCP
- Developer Tools
- Chaos Engineering
- Service Virtualization
---
