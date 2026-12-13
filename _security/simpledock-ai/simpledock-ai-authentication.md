---
anonymous_access: false
api_key_in: []
api_specs:
- filename: simpledock-ai-agent-signup-api-openapi.yml
  format: yaml
  label: SimpleDock Agent signup API
  slug: simpledock-ai-agent-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpledock-ai/openapi/simpledock-ai-agent-signup-api-openapi.yml
- filename: simpledock-ai-analytics-api-openapi.yml
  format: yaml
  label: SimpleDock Analytics API
  slug: simpledock-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpledock-ai/openapi/simpledock-ai-analytics-api-openapi.yml
- filename: simpledock-ai-appointments-api-openapi.yml
  format: yaml
  label: SimpleDock Appointments API
  slug: simpledock-ai-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpledock-ai/openapi/simpledock-ai-appointments-api-openapi.yml
- filename: simpledock-ai-availability-api-openapi.yml
  format: yaml
  label: SimpleDock Availability API
  slug: simpledock-ai-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpledock-ai/openapi/simpledock-ai-availability-api-openapi.yml
- filename: simpledock-ai-locations-api-openapi.yml
  format: yaml
  label: SimpleDock Locations API
  slug: simpledock-ai-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpledock-ai/openapi/simpledock-ai-locations-api-openapi.yml
- filename: simpledock-ai-platform-api-openapi.yml
  format: yaml
  label: SimpleDock Platform API
  slug: simpledock-ai-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpledock-ai/openapi/simpledock-ai-platform-api-openapi.yml
- filename: simpledock-ai-public-api-openapi.yml
  format: yaml
  label: SimpleDock Public API
  slug: simpledock-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpledock-ai/openapi/simpledock-ai-public-api-openapi.yml
- filename: simpledock-ai-webhooks-api-openapi.yml
  format: yaml
  label: SimpleDock Webhooks API
  slug: simpledock-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpledock-ai/openapi/simpledock-ai-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods for SimpleDock
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: SimpleDock Authentication
name_suffix: Authentication
oauth_flows: []
overview: SimpleDock declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: SimpleDock
provider_slug: simpledock-ai
scheme_count: 3
schemes:
- evidence: 'Add the MCP server `https://simpledock.ai/api/v1/mcp` to your client. Its first `401` carries `WWW-Authenticate: Bearer resource_metadata="https://simpledock.ai/.well-known/oauth-protected-resource"`; follow it to the authorization server, register (Dynamic Client Registration or a Client ID Metadata Document), and have the person sign in and approve. PKCE (S256) is required.'
  flows:
  - authorization_code
  how_to_obtain: Register a client with the authorization server (dynamic client registration or client metadata document) and perform the OAuth authorization code flow with PKCE.
  name: OAuth
  type: oauth2
- evidence: '`Authorization: Bearer sd_live_…`. Keys are created in Settings → API and work on every plan.'
  header: Authorization
  how_to_obtain: Create an API key in Settings → API.
  location: header
  name: API key
  type: http-bearer
- evidence: You can end it yourself with RFC 7009 revocation at `https://simpledock.ai/api/oauth/revoke` (send the refresh token and `client_id`).
  how_to_obtain: Send a revocation request to the revocation endpoint with the refresh token and client_id.
  name: Token revocation
  type: other
slug: simpledock-ai-authentication
source_filename: simpledock-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://simpledock.ai/auth.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://simpledock.ai/auth.md\nsources:\n- https://simpledock.ai/auth.md\ndescription: Authentication methods for SimpleDock\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: 'Add the MCP server `https://simpledock.ai/api/v1/mcp` to your client. Its first `401` carries `WWW-Authenticate: Bearer resource_metadata=\"https://simpledock.ai/.well-known/oauth-protected-resource\"`;\n    follow it to the authorization server, register (Dynamic Client Registration or a Client ID Metadata Document), and have the person sign in\n    and approve. PKCE (S256) is required.'\n  flows:\n  - authorization_code\n  how_to_obtain: Register a client with the authorization server (dynamic client registration or client metadata document) and perform the OAuth\n    authorization code flow with PKCE.\n- type: http-bearer\n  name: API key\n  evidence: '`Authorization: Bearer sd_live_…`. Keys are created\
  \ in Settings → API and work on every plan.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Settings → API.\n- type: other\n  name: Token revocation\n  evidence: You can end it yourself with RFC 7009 revocation at `https://simpledock.ai/api/oauth/revoke` (send the refresh token and `client_id`).\n  how_to_obtain: Send a revocation request to the revocation endpoint with the refresh token and client_id.\ndocs: https://simpledock.ai/auth.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/simpledock-ai/authentication/simpledock-ai-authentication.yml
summary_line: 3 schemes
tags:
- Dock Scheduling
- Logistics
- Warehouse
- AI Assistant
---
