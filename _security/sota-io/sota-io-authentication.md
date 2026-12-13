---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sota-io-openapi-generated.yml
  format: yaml
  label: sota.io API
  slug: sota-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sota-io/openapi/_ae-authored/sota-io-openapi-generated.yml
auth_types: []
description: Authentication methods for sota.io
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: sota.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: sota.io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: sota.io
provider_slug: sota-io
scheme_count: 1
schemes:
- evidence: API keys are an alternative to JWT tokens, designed for CI/CD pipelines, scripts, and MCP integration.
  header: Authorization
  how_to_obtain: 'Create an API key via POST https://api.sota.io/v1/api-keys with a JWT in the Authorization: Bearer header.'
  location: header
  name: API Key
  type: apiKey
slug: sota-io-authentication
source_filename: sota-io-authentication.yml
source_heading: Authentication Profile
source_url: https://sota.io/docs/api/authentication
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sota.io/docs/api/authentication\nsources:\n- https://sota.io/docs/api/authentication\n- https://sota.io/docs/api/api-keys\n- https://sota.io/docs/getting-started/introduction\n- https://sota.io/docs/getting-started/quickstart\ndescription: Authentication methods for sota.io\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: API keys are an alternative to JWT tokens, designed for CI/CD pipelines, scripts, and MCP integration.\n  location: header\n  header: Authorization\n  how_to_obtain: 'Create an API key via POST https://api.sota.io/v1/api-keys with a JWT in the Authorization: Bearer header.'\ndocs: https://sota.io/docs/api/authentication\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/sota-io/authentication/sota-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Platform-as-a-Service
- EU
- Cloud
- Deployment
---
