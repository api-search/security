---
anonymous_access: false
api_key_in: []
api_specs:
- filename: keenable-fetch-api-openapi.yml
  format: yaml
  label: Keenable Fetch API
  slug: keenable-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keenable/openapi/keenable-fetch-api-openapi.yml
- filename: keenable-search-api-openapi.yml
  format: yaml
  label: Keenable Search API
  slug: keenable-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keenable/openapi/keenable-search-api-openapi.yml
- filename: keenable-fetch-api-openapi.yml
  format: yaml
  label: Keenable Fetch API
  slug: keenable-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keenable/openapi/keenable-fetch-api-openapi.yml
- filename: keenable-search-api-openapi.yml
  format: yaml
  label: Keenable Search API
  slug: keenable-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keenable/openapi/keenable-search-api-openapi.yml
- filename: keenable-auth-api-openapi.yml
  format: yaml
  label: Keenable Auth API
  slug: keenable-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keenable/openapi/keenable-auth-api-openapi.yml
- filename: keenable-billing-api-openapi.yml
  format: yaml
  label: Keenable Billing API
  slug: keenable-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keenable/openapi/keenable-billing-api-openapi.yml
- filename: keenable-feedback-api-openapi.yml
  format: yaml
  label: Keenable Feedback API
  slug: keenable-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keenable/openapi/keenable-feedback-api-openapi.yml
- filename: keenable-mcp-api-openapi.yml
  format: yaml
  label: Keenable MCP API
  slug: keenable-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keenable/openapi/keenable-mcp-api-openapi.yml
- filename: keenable-monitors-api-openapi.yml
  format: yaml
  label: Keenable Monitors API
  slug: keenable-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keenable/openapi/keenable-monitors-api-openapi.yml
- filename: keenable-monitors-v2-api-openapi.yml
  format: yaml
  label: Keenable Monitors v2 API
  slug: keenable-monitors-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keenable/openapi/keenable-monitors-v2-api-openapi.yml
- filename: keenable-select-api-openapi.yml
  format: yaml
  label: Keenable SELECT API
  slug: keenable-select-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keenable/openapi/keenable-select-api-openapi.yml
- filename: keenable-time-machine-api-openapi.yml
  format: yaml
  label: Keenable Time Machine API
  slug: keenable-time-machine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keenable/openapi/keenable-time-machine-api-openapi.yml
auth_types: []
description: Authentication methods for Keenable API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Keenable Authentication
name_suffix: Authentication
oauth_flows: []
overview: Keenable declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Keenable
provider_slug: keenable
scheme_count: 2
schemes:
- evidence: With a key, send it in the X-API-Key header and read it from the KEENABLE_API_KEY environment variable.
  header: X-API-Key
  how_to_obtain: Create a key in the console or obtain one via device login.
  location: header
  name: API Key
  type: apiKey
- evidence: 'If your client only supports bearer tokens, send Authorization: Bearer keen_<your_key> instead.'
  header: Authorization
  how_to_obtain: Create a key in the console or obtain one via device login.
  location: header
  name: Bearer Token
  type: http-bearer
slug: keenable-authentication
source_filename: keenable-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.keenable.ai/authentication.md
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.keenable.ai/authentication.md\nsources:\n- https://docs.keenable.ai/authentication.md\n- https://docs.keenable.ai/guides/keyless-access.md\n- https://docs.keenable.ai/api-keys.md\n- https://docs.keenable.ai/api-reference/auth-user.md\ndescription: Authentication methods for Keenable API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: With a key, send it in the X-API-Key header and read it from the KEENABLE_API_KEY environment variable.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create a key in the console or obtain one via device login.\n- type: http-bearer\n  name: Bearer Token\n  evidence: 'If your client only supports bearer tokens, send Authorization: Bearer keen_<your_key> instead.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the console or obtain one via device login.\nnote: OAuth flows, OAuth URLs, and\
  \ additional scopes are not documented on the provided pages.\ndocs: https://docs.keenable.ai/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/keenable/authentication/keenable-authentication.yml
summary_line: 2 schemes
tags:
- Web Search
- AI Agents
- AI Labs
- Inference Platforms
- Web Search API
- Pay-as-you-go
---
