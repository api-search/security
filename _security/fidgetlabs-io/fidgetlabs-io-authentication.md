---
anonymous_access: true
api_key_in: []
api_specs:
- filename: fidgetlabs-io-ask-api-openapi.yml
  format: yaml
  label: Fidget Labs Ask API
  slug: fidgetlabs-io-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidgetlabs-io/openapi/fidgetlabs-io-ask-api-openapi.yml
- filename: fidgetlabs-io-eu-ai-act-api-openapi.yml
  format: yaml
  label: Fidget Labs EU AI Act API
  slug: fidgetlabs-io-eu-ai-act-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidgetlabs-io/openapi/fidgetlabs-io-eu-ai-act-api-openapi.yml
- filename: fidgetlabs-io-jobs-api-openapi.yml
  format: yaml
  label: Fidget Labs Jobs API
  slug: fidgetlabs-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidgetlabs-io/openapi/fidgetlabs-io-jobs-api-openapi.yml
- filename: fidgetlabs-io-offers-api-openapi.yml
  format: yaml
  label: Fidget Labs Offers API
  slug: fidgetlabs-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidgetlabs-io/openapi/fidgetlabs-io-offers-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Fidget Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fidget Labs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Fidget Labs
provider_slug: fidgetlabs-io
scheme_count: 1
schemes:
- applies_to:
  - https://fidgetlabs.io/api/v1
  - https://fidgetlabs.io/ask
  - https://fidgetlabs.io/api/mcp
  description: There is no API key to request and no account to create. Every endpoint is read-only and stateless.
  name: anonymous
  type: none
slug: fidgetlabs-io-authentication
source_filename: fidgetlabs-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Fidget Labs authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://fidgetlabs.io/developers\ndocs: https://fidgetlabs.io/developers\nschemes:\n- type: none\n  name: anonymous\n  description: There is no API key to request and no account to create. Every endpoint is read-only and stateless.\n  applies_to:\n  - https://fidgetlabs.io/api/v1\n  - https://fidgetlabs.io/ask\n  - https://fidgetlabs.io/api/mcp\nevidence:\n- url: https://fidgetlabs.io/.well-known/oauth-protected-resource\n  http_status: 200\n  note: 'authentication_required: false; authorization_servers: []; scopes_supported: []'\nnote: The OpenAPI declares no securitySchemes, matching the docs. Rate limiting is by client IP.\n"
source_yaml_url: https://artifacts.apis.io/fidgetlabs-io/authentication/fidgetlabs-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Consulting
- Systems Integrator
- Artificial Intelligence
- EU AI Act
- MCP
- Compliance
- Digital Transformation
---
