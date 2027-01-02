---
anonymous_access: false
api_key_in: []
api_specs:
- filename: surface-labs-openapi-generated.yml
  format: yaml
  label: Surface Forms API
  slug: surface-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surface-labs/openapi/_ae-authored/surface-labs-openapi-generated.yml
auth_types: []
description: Authentication for the Surface Forms REST API (environment-scoped API key in x-api-key) and the hosted Surface MCP server (the same API key as a Bearer token, or OAuth 2.1 with dynamic client registration and PKCE). The docs MCP server at https://docs.withsurface.com/mcp needs no authentication.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Surface Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Surface Labs declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Surface Labs
provider_slug: surface-labs
scheme_count: 3
schemes:
- applies_to: https://forms.withsurface.com/api/v1
  evidence: 'Include your API key in the x-api-key header for all API requests:'
  header: x-api-key
  how_to_obtain: Create an API key in Settings > API Keys in the Surface dashboard; the key is shown once after creation.
  location: header
  name: API Key
  type: apiKey
- applies_to: https://app.withsurface.com/mcp
  authorization_url: https://app.withsurface.com/mcp/oauth/authorize
  evidence: Connect your account After adding the connector, click the Connect button to authenticate with your Surface account via OAuth.
  flows:
  - authorization_code
  - refresh_token
  how_to_obtain: Use the Connectors page (claude.ai/customize/connectors) to add a custom connector and authenticate via the Surface account OAuth flow.
  metadata: https://app.withsurface.com/.well-known/oauth-authorization-server (HTTP 200, probed 2026-12-24); protected resource metadata at https://app.withsurface.com/.well-known/oauth-protected-resource (HTTP 200)
  name: Claude OAuth
  pkce: S256
  registration_endpoint: https://app.withsurface.com/mcp/oauth/register
  scopes:
  - mcp:read,mcp:write
  token_url: https://app.withsurface.com/mcp/oauth/token
  type: oauth2
- applies_to: https://app.withsurface.com/mcp
  docs: https://www.withsurface.com/docs/mcp-server/setup
  evidence: '"headers": { "Authorization": "Bearer <your-api-key>" }'
  header: Authorization
  location: header
  name: MCP API key (Bearer)
  scheme: bearer
  type: http
slug: surface-labs-authentication
source_filename: surface-labs-authentication.yml
source_heading: Authentication Profile
source_url: https://www.withsurface.com/docs/build/api-reference/api-keys
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.withsurface.com/docs/build/api-reference/api-keys\nsources:\n- https://www.withsurface.com/docs/build/api-reference/api-keys\n- https://www.withsurface.com/docs/mcp-server/claude-oauth-setup\n- https://www.withsurface.com/docs/quickstart\ndescription: Authentication for the Surface Forms REST API (environment-scoped API key in x-api-key) and the hosted Surface MCP server (the same API key as a Bearer token, or OAuth 2.1 with dynamic client registration and PKCE). The docs MCP server at https://docs.withsurface.com/mcp needs no authentication.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Include your API key in the x-api-key header for all API requests:'\n  location: header\n  header: x-api-key\n  how_to_obtain: Create an API key in Settings > API Keys in the Surface dashboard; the key is shown once after creation.\n  applies_to: https://forms.withsurface.com/api/v1\n\
  - type: oauth2\n  name: Claude OAuth\n  evidence: Connect your account After adding the connector, click the Connect button to authenticate with your Surface account via OAuth.\n  how_to_obtain: Use the Connectors page (claude.ai/customize/connectors) to add a custom connector and authenticate via the Surface account OAuth flow.\n  applies_to: https://app.withsurface.com/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_url: https://app.withsurface.com/mcp/oauth/authorize\n  token_url: https://app.withsurface.com/mcp/oauth/token\n  registration_endpoint: https://app.withsurface.com/mcp/oauth/register\n  pkce: S256\n  scopes:\n  - mcp:read,mcp:write\n  metadata: https://app.withsurface.com/.well-known/oauth-authorization-server (HTTP 200, probed 2026-12-24); protected resource metadata at https://app.withsurface.com/.well-known/oauth-protected-resource (HTTP 200)\n- type: http\n  scheme: bearer\n  name: MCP API key (Bearer)\n  evidence: '\"headers\": { \"Authorization\"\
  : \"Bearer <your-api-key>\" }'\n  location: header\n  header: Authorization\n  applies_to: https://app.withsurface.com/mcp\n  docs: https://www.withsurface.com/docs/mcp-server/setup\ndocs: https://www.withsurface.com/docs/build/api-reference/api-keys\n"
source_yaml_url: https://artifacts.apis.io/surface-labs/authentication/surface-labs-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Marketing
- Lead Generation
- Forms
- Lead Routing
- Scheduling
- Data Enrichment
- Artificial Intelligence
- AI Agents
- MCP
- B2B
- Sales
---
