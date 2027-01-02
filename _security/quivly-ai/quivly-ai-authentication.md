---
anonymous_access: false
api_key_in: []
api_specs:
- filename: quivly-ai-openapi-generated.yml
  format: yaml
  label: Quivly Usage Push API
  slug: quivly-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quivly-ai/openapi/_ae-authored/quivly-ai-openapi-generated.yml
auth_types: []
description: Quivly uses organization API keys sent as bearer tokens for the Usage Push API, and per-user OAuth 2.0 (WorkOS AuthKit authorization server, PKCE S256, dynamic client registration) for the hosted MCP server. API keys do not grant MCP access.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Quivly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Quivly declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Quivly
provider_slug: quivly-ai
scheme_count: 2
schemes:
- evidence: 'Use it as a bearer token:'
  header: Authorization
  how_to_obtain: Create an API key under General → Developer in the Quivly UI; the full secret is shown only once.
  location: header
  name: Authorization
  type: apiKey
- authorization_endpoint: https://interested-smoke-57.authkit.app/oauth2/authorize
  authorization_server: https://interested-smoke-57.authkit.app
  evidence: The first connection opens your browser once to sign in to Quivly (OAuth). Access follows the signed-in user and is scoped to their organization.
  flows:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  - urn:ietf:params:oauth:grant-type:token-exchange
  metadata: https://mcp.quivly.ai/.well-known/oauth-authorization-server (probed 200); https://mcp.quivly.ai/.well-known/oauth-protected-resource (probed 200)
  name: Quivly MCP OAuth
  pkce:
  - S256
  registration_endpoint: https://interested-smoke-57.authkit.app/oauth2/register
  scopes:
  - openid
  - profile
  - email
  - offline_access
  surface: https://mcp.quivly.ai
  type: oauth2
slug: quivly-ai-authentication
source_filename: quivly-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.quivly.ai/developers/api-keys.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local); upgraded by enrichment pass\nsource: https://docs.quivly.ai/developers/api-keys.md\nsources:\n- https://docs.quivly.ai/developers/api-keys.md\n- https://docs.quivly.ai/updates/releases/2026-10-29-connect-granola-directly-with-an-api-key.md\n- https://docs.quivly.ai/quickstart-admin.md\n- https://docs.quivly.ai/updates/releases/2026-08-03-catch-workflow-setup-problems-before-publishing.md\n- https://docs.quivly.ai/developers/mcp-server.md\ndescription: Quivly uses organization API keys sent as bearer tokens for the Usage Push API, and per-user OAuth 2.0 (WorkOS AuthKit authorization\n  server, PKCE S256, dynamic client registration) for the hosted MCP server. API keys do not grant MCP access.\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: 'Use it as a bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key under General → Developer in\
  \ the Quivly UI; the full secret is shown only once.\n- type: oauth2\n  name: Quivly MCP OAuth\n  surface: https://mcp.quivly.ai\n  flows:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  - urn:ietf:params:oauth:grant-type:token-exchange\n  authorization_server: https://interested-smoke-57.authkit.app\n  authorization_endpoint: https://interested-smoke-57.authkit.app/oauth2/authorize\n  registration_endpoint: https://interested-smoke-57.authkit.app/oauth2/register\n  pkce:\n  - S256\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  evidence: The first connection opens your browser once to sign in to Quivly (OAuth). Access follows the signed-in user and is scoped to their\n    organization.\n  metadata: https://mcp.quivly.ai/.well-known/oauth-authorization-server (probed 200); https://mcp.quivly.ai/.well-known/oauth-protected-resource\n    (probed 200)\nnote: API keys are organization-scoped with no per-key permission levels;\
  \ one key per organization. The MCP server derives access from the signed-in\n  user's workspace role rather than OAuth write scopes.\ndocs: https://docs.quivly.ai/developers/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/quivly-ai/authentication/quivly-ai-authentication.yml
summary_line: 2 schemes
tags:
- Customer Success
- AI Agents
- Post-Sales
- Customer Health
- Product Usage
- MCP
- Integration
- Company
---
