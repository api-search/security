---
anonymous_access: true
api_key_in: []
api_specs:
- filename: a2uicatalog-ai-catalog-api-openapi.yml
  format: yaml
  label: A2UI Atomic Catalog Catalog API
  slug: a2uicatalog-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2uicatalog-ai/openapi/a2uicatalog-ai-catalog-api-openapi.yml
- filename: a2uicatalog-ai-compose-api-openapi.yml
  format: yaml
  label: A2UI Atomic Catalog Compose API
  slug: a2uicatalog-ai-compose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2uicatalog-ai/openapi/a2uicatalog-ai-compose-api-openapi.yml
- filename: a2uicatalog-ai-data-api-openapi.yml
  format: yaml
  label: A2UI Atomic Catalog Data API
  slug: a2uicatalog-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2uicatalog-ai/openapi/a2uicatalog-ai-data-api-openapi.yml
- filename: a2uicatalog-ai-mcp-api-openapi.yml
  format: yaml
  label: A2UI Atomic Catalog MCP API
  slug: a2uicatalog-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2uicatalog-ai/openapi/a2uicatalog-ai-mcp-api-openapi.yml
- filename: a2uicatalog-ai-render-api-openapi.yml
  format: yaml
  label: A2UI Atomic Catalog Render API
  slug: a2uicatalog-ai-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2uicatalog-ai/openapi/a2uicatalog-ai-render-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: A2UI Atomic Catalog Authentication
name_suffix: Authentication
oauth_flows: []
overview: A2UI Atomic Catalog declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: A2UI Atomic Catalog
provider_slug: a2uicatalog-ai
scheme_count: 4
schemes:
- applies_to:
  - https://a2uicatalog.ai/mcp
  - REST endpoints in openapi/a2uicatalog-ai-openapi.yml
  name: none
  type: none
- applies_to:
  - https://a2uicatalog.ai/mcp-auth
  authorization_url: https://a2uicatalog.ai/mcp-oauth/authorize
  flow: authorizationCode
  metadata:
  - https://a2uicatalog.ai/.well-known/oauth-authorization-server
  - https://a2uicatalog.ai/.well-known/oauth-protected-resource/mcp-auth
  name: oauth2
  pkce: S256
  refresh: true
  token_lifetime: Access tokens expire in 1 hour and refresh tokens in 30 days
  token_url: https://a2uicatalog.ai/mcp-oauth/token
  type: oauth2
- applies_to:
  - https://a2uicatalog.ai/mcp-auth
  header: X-Api-Key
  in: header
  name: apiKey
  type: apiKey
- applies_to:
  - https://a2uicatalog.ai/mcp-auth
  name: basic
  scheme: basic
  type: http
slug: a2uicatalog-ai-authentication
source_filename: a2uicatalog-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: A2UI Atomic Catalog authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://a2uicatalog.ai/auth.md\ndocs: https://a2uicatalog.ai/auth.md\ndefault: none\nsummary: The public /mcp endpoint and REST API need no API key, signup or OAuth; rate limits are enforced per SHA-256 hash of the client IP. A credentialed variant /mcp-auth serves the same tools for platforms\n  that require attributed access, with manually provisioned credentials (no self-service or RFC 7591 dynamic registration).\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - https://a2uicatalog.ai/mcp\n  - REST endpoints in openapi/a2uicatalog-ai-openapi.yml\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_url: https://a2uicatalog.ai/mcp-oauth/authorize\n  token_url: https://a2uicatalog.ai/mcp-oauth/token\n  refresh: true\n  token_lifetime: Access tokens expire in 1 hour and refresh tokens in 30 days\n  applies_to:\n  - https://a2uicatalog.ai/mcp-auth\n\
  \  metadata:\n  - https://a2uicatalog.ai/.well-known/oauth-authorization-server\n  - https://a2uicatalog.ai/.well-known/oauth-protected-resource/mcp-auth\n- name: apiKey\n  type: apiKey\n  in: header\n  header: X-Api-Key\n  applies_to:\n  - https://a2uicatalog.ai/mcp-auth\n- name: basic\n  type: http\n  scheme: basic\n  applies_to:\n  - https://a2uicatalog.ai/mcp-auth\nregistration: manual, one client_id per organization, via issue or https://a2uicatalog.ai/contact/\n"
source_yaml_url: https://artifacts.apis.io/a2uicatalog-ai/authentication/a2uicatalog-ai-authentication.yml
summary_line: 4 schemes
tags:
- Company
- A2UI
- Generative UI
- MCP
- AI Agents
- User Interface
- Rendering
- Open Source
---
