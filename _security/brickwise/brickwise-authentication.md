---
anonymous_access: false
api_key_in: []
api_specs:
- filename: brickwise-openapi-generated.yml
  format: yaml
  label: Brickwise REST API
  slug: brickwise-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brickwise/openapi/_ae-authored/brickwise-openapi-generated.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Brickwise AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Brickwise AI secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Brickwise AI
provider_slug: brickwise
scheme_count: 2
schemes:
- description: All requests to the API must be authenticated using a Bearer token in the Authorization header. You can generate API keys in your organization settings.
  header: Authorization
  in: header
  key_management: Organization API keys are created under Account -> Organization Settings -> Integrations -> API Keys ("Create API key"); the key is shown once.
  key_management_source: https://docs.brickwiseai.com/mcp-server
  name: bearer
  scheme: bearer
  sources:
  - openapi/_ae-authored/brickwise-openapi-generated.yml
  - https://docs.brickwiseai.com/api
  type: http
- description: 'For the remote MCP server, Claude custom connectors pass the API key as the token URL query parameter (https://app.brickwiseai.com/api/mcp?token=<YOUR_BRICKWISE_API_KEY>) because they do not support custom headers; other clients (Perplexity) send it as Authorization: Bearer <key>. The API key scopes every request to the organization.'
  in: query
  name: mcp-token-query
  parameter: token
  sources:
  - https://docs.brickwiseai.com/mcp-server
  surface: MCP (https://app.brickwiseai.com/api/mcp)
  type: apiKey
slug: brickwise-authentication
source_filename: brickwise-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: searched\nsource: https://docs.brickwiseai.com/api\ndocs: https://docs.brickwiseai.com/api\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: 'All requests to the API must be authenticated using a Bearer token in the Authorization header. You can generate API keys in your organization settings.'\n  key_management: 'Organization API keys are created under Account -> Organization Settings -> Integrations -> API Keys (\"Create API key\"); the key is shown once.'\n  key_management_source: https://docs.brickwiseai.com/mcp-server\n  sources:\n  - openapi/_ae-authored/brickwise-openapi-generated.yml\n  - https://docs.brickwiseai.com/api\n- name: mcp-token-query\n  type: apiKey\n  in: query\n  parameter: token\n  surface: MCP (https://app.brickwiseai.com/api/mcp)\n  description: 'For the remote MCP server, Claude custom connectors pass the API key as the token\
  \ URL query parameter (https://app.brickwiseai.com/api/mcp?token=<YOUR_BRICKWISE_API_KEY>) because they do not support custom headers; other clients (Perplexity) send it as Authorization: Bearer <key>. The API key scopes every request to the organization.'\n  sources:\n  - https://docs.brickwiseai.com/mcp-server\noauth: none documented\n"
source_yaml_url: https://artifacts.apis.io/brickwise/authentication/brickwise-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Property Management
- Real Estate
- Proptech
- Artificial Intelligence
- Rent Collection
- Maintenance
- Leasing
---
