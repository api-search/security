---
anonymous_access: false
api_key_in: []
api_specs:
- filename: snipara-com-admin-api-openapi.yml
  format: yaml
  label: Snipara Admin API
  slug: snipara-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-admin-api-openapi.yml
- filename: snipara-com-document-imports-api-openapi.yml
  format: yaml
  label: Snipara Document Imports API
  slug: snipara-com-document-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-document-imports-api-openapi.yml
- filename: snipara-com-graphify-adapter-api-openapi.yml
  format: yaml
  label: Snipara Graphify Adapter API
  slug: snipara-com-graphify-adapter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-graphify-adapter-api-openapi.yml
- filename: snipara-com-health-api-openapi.yml
  format: yaml
  label: Snipara Health API
  slug: snipara-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-health-api-openapi.yml
- filename: snipara-com-integrator-api-openapi.yml
  format: yaml
  label: Snipara Integrator API
  slug: snipara-com-integrator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-integrator-api-openapi.yml
- filename: snipara-com-knowledge-lifecycle-api-openapi.yml
  format: yaml
  label: Snipara Knowledge Lifecycle API
  slug: snipara-com-knowledge-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-knowledge-lifecycle-api-openapi.yml
- filename: snipara-com-mcp-api-openapi.yml
  format: yaml
  label: Snipara MCP API
  slug: snipara-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-mcp-api-openapi.yml
- filename: snipara-com-mcp-oauth-api-openapi.yml
  format: yaml
  label: Snipara MCP OAuth API
  slug: snipara-com-mcp-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-mcp-oauth-api-openapi.yml
- filename: snipara-com-mcp-transport-api-openapi.yml
  format: yaml
  label: Snipara MCP Transport API
  slug: snipara-com-mcp-transport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-mcp-transport-api-openapi.yml
- filename: snipara-com-memories-api-openapi.yml
  format: yaml
  label: Snipara Memories API
  slug: snipara-com-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-memories-api-openapi.yml
- filename: snipara-com-sse-api-openapi.yml
  format: yaml
  label: Snipara SSE API
  slug: snipara-com-sse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-sse-api-openapi.yml
auth_types: []
description: Snipara supports API keys and OAuth (including device flow) for authentication.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Snipara Authentication
name_suffix: Authentication
oauth_flows: []
overview: Snipara declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Snipara
provider_slug: snipara-com
scheme_count: 2
schemes:
- evidence: 'Snipara supports multiple authentication methods: API keys for programmatic access, OAuth for interactive flows, and device flow for CLI tools.'
  header: X-API-Key
  how_to_obtain: Create API Key in Project > API Keys in dashboard; copy the key shown once.
  location: header
  name: API Key
  type: apiKey
- authorize_url: https://www.snipara.com/api/oauth/device/code
  evidence: 'OAuth Token (for device flow) Authorization: Bearer snipara_at_your_token_here'
  header: Authorization
  how_to_obtain: 'Use the device flow: POST to the device code endpoint to get a device_code and user_code, have the user approve, then poll the token endpoint to receive an access_token.'
  location: header
  name: OAuth Token
  token_url: https://www.snipara.com/api/oauth/device/token
  type: http-bearer
slug: snipara-com-authentication
source_filename: snipara-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.snipara.com/docs/guides/authentication
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.snipara.com/docs/guides/authentication\nsources:\n- https://www.snipara.com/docs/guides/authentication\n- https://www.snipara.com/docs/getting-started\n- https://www.snipara.com/docs/integration/ai-agents\n- https://www.snipara.com/docs/integration/create-snipara\ndescription: Snipara supports API keys and OAuth (including device flow) for authentication.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Snipara supports multiple authentication methods: API keys for programmatic access, OAuth for interactive flows, and device flow\n    for CLI tools.'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create API Key in Project > API Keys in dashboard; copy the key shown once.\n- type: http-bearer\n  name: OAuth Token\n  evidence: 'OAuth Token (for device flow) Authorization: Bearer snipara_at_your_token_here'\n  location: header\n  header: Authorization\n\
  \  token_url: https://www.snipara.com/api/oauth/device/token\n  authorize_url: https://www.snipara.com/api/oauth/device/code\n  how_to_obtain: 'Use the device flow: POST to the device code endpoint to get a device_code and user_code, have the user approve, then poll the\n    token endpoint to receive an access_token.'\ndocs: https://www.snipara.com/docs/guides/authentication\n"
source_yaml_url: https://artifacts.apis.io/snipara-com/authentication/snipara-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Developer Tools
- Project Management
- Memory
- Context
---
