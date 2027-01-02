---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lark-openapi-generated.yml
  format: yaml
  label: Lark API
  slug: lark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lark/openapi/_ae-authored/lark-openapi-generated.yml
auth_types: []
description: Lark uses an API key for authentication.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Lark Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lark declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Lark
provider_slug: lark
scheme_count: 2
schemes:
- evidence: 'Lark exposes a remote MCP server at: https://api.getlark.ai/mcp?api_key=<API_KEY>'
  how_to_obtain: Create a Lark API key from Settings > API Keys.
  location: query
  name: API Key (query)
  type: apiKey
- evidence: '"X-API-Key": "<API_KEY>"'
  header: X-API-Key
  how_to_obtain: Create a Lark API key from Settings > API Keys.
  location: header
  name: API Key (header)
  type: apiKey
slug: lark-authentication
source_filename: lark-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.getlark.ai/quickstart.md
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.getlark.ai/quickstart.md\nsources:\n- https://docs.getlark.ai/quickstart.md\n- https://docs.getlark.ai/mcp-quickstart.md\n- https://docs.getlark.ai/mcp-quickstart\n- https://docs.getlark.ai/quickstart\ndescription: Lark uses an API key for authentication.\nschemes:\n- type: apiKey\n  name: API Key (query)\n  evidence: 'Lark exposes a remote MCP server at: https://api.getlark.ai/mcp?api_key=<API_KEY>'\n  location: query\n  how_to_obtain: Create a Lark API key from Settings > API Keys.\n- type: apiKey\n  name: API Key (header)\n  evidence: '\"X-API-Key\": \"<API_KEY>\"'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create a Lark API key from Settings > API Keys.\ndocs: https://docs.getlark.ai/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/lark/authentication/lark-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Testing
- Monitoring
- Synthetic
- Reliability
---
