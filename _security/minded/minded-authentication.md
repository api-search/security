---
anonymous_access: false
api_key_in: []
api_specs:
- filename: minded-api-reference-openapi-generated.yml
  format: yaml
  label: Minded API reference API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minded/openapi/_ae-authored/minded-api-reference-openapi-generated.yml
- filename: minded-core-openapi-generated.yml
  format: yaml
  label: Minded core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minded/openapi/_ae-authored/minded-core-openapi-generated.yml
- filename: minded-developers-openapi-generated.yml
  format: yaml
  label: Minded Developers API
  slug: developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minded/openapi/_ae-authored/minded-developers-openapi-generated.yml
auth_types: []
description: Authentication uses an API key sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Minded Authentication
name_suffix: Authentication
oauth_flows: []
overview: Minded declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Minded
provider_slug: minded
scheme_count: 1
schemes:
- evidence: 'Its MCP server is https://mcp.minded.com, with the header "Authorization: Bearer $MINDED_API_KEY" (read the key from the environment, never print it).'
  header: Authorization
  how_to_obtain: Create a key in Settings › API keys, copy the displayed value, and store it securely.
  location: header
  name: API Key
  type: http-bearer
slug: minded-authentication
source_filename: minded-authentication.yml
source_heading: Authentication Profile
source_url: https://www.minded.com/docs/developers/api-keys
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.minded.com/docs/developers/api-keys\nsources:\n- https://www.minded.com/docs/developers/api-keys\n- https://www.minded.com/docs/developers/quickstart\ndescription: Authentication uses an API key sent as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Its MCP server is https://mcp.minded.com, with the header \"Authorization: Bearer $MINDED_API_KEY\" (read the key from the environment,\n    never print it).'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in Settings › API keys, copy the displayed value, and store it securely.\ndocs: https://www.minded.com/docs/developers/api-keys\n"
source_yaml_url: https://artifacts.apis.io/minded/authentication/minded-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Automation
- Software-as-a-Service
- Enterprise
- Productivity
---
