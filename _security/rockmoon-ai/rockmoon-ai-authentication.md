---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rockmoon-ai-core-openapi-generated.yml
  format: yaml
  label: Rockmoon core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockmoon-ai/openapi/_ae-authored/rockmoon-ai-core-openapi-generated.yml
- filename: rockmoon-ai-financials-openapi-generated.yml
  format: yaml
  label: Rockmoon financials API
  slug: financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockmoon-ai/openapi/_ae-authored/rockmoon-ai-financials-openapi-generated.yml
- filename: rockmoon-ai-segments-openapi-generated.yml
  format: yaml
  label: Rockmoon segments API
  slug: segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockmoon-ai/openapi/_ae-authored/rockmoon-ai-segments-openapi-generated.yml
auth_types: []
description: Clients authenticate by sending their API key in the X-API-Key header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rockmoon Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rockmoon declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Rockmoon
provider_slug: rockmoon-ai
scheme_count: 1
schemes:
- evidence: The contract is just "streamable HTTP transport at https://mcp.rockmoon.ai/mcp , send your API key in the X-API-Key header."
  header: X-API-Key
  location: header
  name: API Key
  type: apiKey
slug: rockmoon-ai-authentication
source_filename: rockmoon-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://api.rockmoon.ai/docs/mcp
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.rockmoon.ai/docs/mcp\nsources:\n- https://api.rockmoon.ai/docs/mcp\ndescription: Clients authenticate by sending their API key in the X-API-Key header.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: The contract is just \"streamable HTTP transport at https://mcp.rockmoon.ai/mcp , send your API key in the X-API-Key header.\"\n  location: header\n  header: X-API-Key\ndocs: https://api.rockmoon.ai/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/rockmoon-ai/authentication/rockmoon-ai-authentication.yml
summary_line: 1 scheme
tags:
- Financial Data
- Artificial Intelligence
- MCP
- XBRL
- Audited
---
