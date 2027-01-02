---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: parsewise-agents-api-openapi.yml
  format: yaml
  label: Parsewise Agents API
  slug: parsewise-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-agents-api-openapi.yml
- filename: parsewise-dimensions-api-openapi.yml
  format: yaml
  label: Parsewise Dimensions API
  slug: parsewise-dimensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-dimensions-api-openapi.yml
- filename: parsewise-documents-api-openapi.yml
  format: yaml
  label: Parsewise Documents API
  slug: parsewise-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-documents-api-openapi.yml
- filename: parsewise-extract-api-openapi.yml
  format: yaml
  label: Parsewise Extract API
  slug: parsewise-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-extract-api-openapi.yml
- filename: parsewise-extractions-api-openapi.yml
  format: yaml
  label: Parsewise Extractions API
  slug: parsewise-extractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-extractions-api-openapi.yml
- filename: parsewise-file-edit-api-openapi.yml
  format: yaml
  label: Parsewise File Edit API
  slug: parsewise-file-edit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-file-edit-api-openapi.yml
- filename: parsewise-projects-api-openapi.yml
  format: yaml
  label: Parsewise Projects API
  slug: parsewise-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-projects-api-openapi.yml
- filename: parsewise-results-api-openapi.yml
  format: yaml
  label: Parsewise Results API
  slug: parsewise-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-results-api-openapi.yml
- filename: parsewise-tags-api-openapi.yml
  format: yaml
  label: Parsewise Tags API
  slug: parsewise-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-tags-api-openapi.yml
- filename: parsewise-webhooks-api-openapi.yml
  format: yaml
  label: Parsewise Webhooks API
  slug: parsewise-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-webhooks-api-openapi.yml
- filename: parsewise-workflows-api-openapi.yml
  format: yaml
  label: Parsewise Workflows API
  slug: parsewise-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-workflows-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Parsewise Authentication
name_suffix: Authentication
oauth_flows: []
overview: Parsewise secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Parsewise
provider_slug: parsewise
scheme_count: 2
schemes:
- description: API key with pw_live_ prefix.
  docs: https://docs.parsewise.ai/api
  in: header
  key_prefix: pw_live_
  name: ApiKeyAuth
  parameter: X-API-Key
  provisioning: Developer page > API Keys tab in app.parsewise.ai; Primary and Secondary key slots; full key shown once; rotate or revoke from the same page.
  scope: organisation
  sources:
  - openapi/parsewise-openapi.yml
  type: apiKey
- authorization_endpoint: https://api.parsewise.ai/mcp/oauth/authorize
  description: 'Recommended for MCP clients: OAuth discovery via protected-resource metadata and an Auth0 login for the Parsewise organisation. X-API-Key is accepted as an alternative and takes precedence when both are present.'
  flows:
  - authorization_code (PKCE S256)
  - refresh_token
  metadata:
  - https://api.parsewise.ai/.well-known/oauth-protected-resource/mcp
  - https://api.parsewise.ai/.well-known/oauth-authorization-server
  name: MCP OAuth
  registration_endpoint: https://api.parsewise.ai/mcp/oauth/register
  sources:
  - https://docs.parsewise.ai/parsewise-mcp
  - https://api.parsewise.ai/.well-known/oauth-authorization-server
  surface: https://api.parsewise.ai/mcp
  token_endpoint: https://api.parsewise.ai/mcp/oauth/token
  type: oauth2
slug: parsewise-authentication
source_filename: parsewise-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.parsewise.ai/api\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key with pw_live_ prefix.\n  sources:\n  - openapi/parsewise-openapi.yml\n  key_prefix: pw_live_\n  scope: organisation\n  provisioning: Developer page > API Keys tab in app.parsewise.ai; Primary and Secondary key slots; full key shown once; rotate or revoke from the same page.\n  docs: https://docs.parsewise.ai/api\n- name: MCP OAuth\n  type: oauth2\n  surface: https://api.parsewise.ai/mcp\n  flows:\n  - authorization_code (PKCE S256)\n  - refresh_token\n  authorization_endpoint: https://api.parsewise.ai/mcp/oauth/authorize\n  token_endpoint: https://api.parsewise.ai/mcp/oauth/token\n  registration_endpoint: https://api.parsewise.ai/mcp/oauth/register\n  metadata:\n  - https://api.parsewise.ai/.well-known/oauth-protected-resource/mcp\n\
  \  - https://api.parsewise.ai/.well-known/oauth-authorization-server\n  description: 'Recommended for MCP clients: OAuth discovery via protected-resource metadata and an Auth0 login for the Parsewise organisation. X-API-Key is accepted as an alternative and takes precedence when both are present.'\n  sources:\n  - https://docs.parsewise.ai/parsewise-mcp\n  - https://api.parsewise.ai/.well-known/oauth-authorization-server\ndocs: https://docs.parsewise.ai/api\n"
source_yaml_url: https://artifacts.apis.io/parsewise/authentication/parsewise-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Insurance
- Underwriting
- Claims
- Portfolio Analytics
- Artificial Intelligence
- Brokerage
- MGAs
---
