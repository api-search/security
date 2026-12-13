---
anonymous_access: false
api_key_in: []
api_specs:
- filename: viralnote-app-accounts-api-openapi.yml
  format: yaml
  label: ViralNote Accounts API
  slug: viralnote-app-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-accounts-api-openapi.yml
- filename: viralnote-app-ai-visibility-api-openapi.yml
  format: yaml
  label: ViralNote AI Visibility API
  slug: viralnote-app-ai-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-ai-visibility-api-openapi.yml
- filename: viralnote-app-analytics-api-openapi.yml
  format: yaml
  label: ViralNote Analytics API
  slug: viralnote-app-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-analytics-api-openapi.yml
- filename: viralnote-app-api-keys-api-openapi.yml
  format: yaml
  label: ViralNote API keys API
  slug: viralnote-app-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-api-keys-api-openapi.yml
- filename: viralnote-app-billing-api-openapi.yml
  format: yaml
  label: ViralNote Billing API
  slug: viralnote-app-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-billing-api-openapi.yml
- filename: viralnote-app-brands-api-openapi.yml
  format: yaml
  label: ViralNote Brands API
  slug: viralnote-app-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-brands-api-openapi.yml
- filename: viralnote-app-comments-api-openapi.yml
  format: yaml
  label: ViralNote Comments API
  slug: viralnote-app-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-comments-api-openapi.yml
- filename: viralnote-app-credits-api-openapi.yml
  format: yaml
  label: ViralNote Credits API
  slug: viralnote-app-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-credits-api-openapi.yml
- filename: viralnote-app-generate-api-openapi.yml
  format: yaml
  label: ViralNote Generate API
  slug: viralnote-app-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-generate-api-openapi.yml
- filename: viralnote-app-media-api-openapi.yml
  format: yaml
  label: ViralNote Media API
  slug: viralnote-app-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-media-api-openapi.yml
- filename: viralnote-app-posts-api-openapi.yml
  format: yaml
  label: ViralNote Posts API
  slug: viralnote-app-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-posts-api-openapi.yml
- filename: viralnote-app-products-api-openapi.yml
  format: yaml
  label: ViralNote Products API
  slug: viralnote-app-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-products-api-openapi.yml
- filename: viralnote-app-social-accounts-api-openapi.yml
  format: yaml
  label: ViralNote Social Accounts API
  slug: viralnote-app-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-social-accounts-api-openapi.yml
- filename: viralnote-app-system-api-openapi.yml
  format: yaml
  label: ViralNote System API
  slug: viralnote-app-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-system-api-openapi.yml
- filename: viralnote-app-webhooks-api-openapi.yml
  format: yaml
  label: ViralNote Webhooks API
  slug: viralnote-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods for ViralNote API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: ViralNote Authentication
name_suffix: Authentication
oauth_flows: []
overview: ViralNote declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: ViralNote
provider_slug: viralnote-app
scheme_count: 3
schemes:
- evidence: Send the key as the x-api-key header (preferred), or as a bearer token in Authorization .
  header: x-api-key
  how_to_obtain: User creates a key in Settings → API keys and copies the shown value.
  location: header
  name: API key
  type: apiKey
- evidence: Send the key as the x-api-key header (preferred), or as a bearer token in Authorization .
  header: Authorization
  how_to_obtain: User creates a key in Settings → API keys and uses the key as a bearer token.
  location: header
  name: Bearer token
  type: http-bearer
- authorize_url: https://dashboard.viralnote.app/oauth/authorize
  evidence: OAuth 2.0 authorization code + PKCE
  flows:
  - authorization_code
  how_to_obtain: Register the client via POST https://dashboard.viralnote.app/api/mcp/oauth/register, then have the user authorize at the authorize URL and exchange the code at https://dashboard.viralnote.app/api/mcp/oauth/token.
  name: OAuth 2.0 authorization code with PKCE
  scopes:
  - posts:read
  - posts:write
  - posts:publish
  - comments:read
  - comments:reply
  - comments:moderate
  - analytics:read
  - webhooks:manage
  - credits:read
  - credits:write
  type: oauth2
slug: viralnote-app-authentication
source_filename: viralnote-app-authentication.yml
source_heading: Authentication Profile
source_url: https://www.viralnote.app/.well-known/oauth-protected-resource
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.viralnote.app/.well-known/oauth-protected-resource\nsources:\n- https://www.viralnote.app/.well-known/oauth-protected-resource\n- https://www.viralnote.app/developers/auth\n- https://www.viralnote.app/auth.md\n- https://www.viralnote.app/mcp\ndescription: Authentication methods for ViralNote API\nschemes:\n- type: apiKey\n  name: API key\n  evidence: Send the key as the x-api-key header (preferred), or as a bearer token in Authorization .\n  location: header\n  header: x-api-key\n  how_to_obtain: User creates a key in Settings → API keys and copies the shown value.\n- type: http-bearer\n  name: Bearer token\n  evidence: Send the key as the x-api-key header (preferred), or as a bearer token in Authorization .\n  location: header\n  header: Authorization\n  how_to_obtain: User creates a key in Settings → API keys and uses the key as a bearer token.\n- type: oauth2\n  name:\
  \ OAuth 2.0 authorization code with PKCE\n  evidence: OAuth 2.0 authorization code + PKCE\n  flows:\n  - authorization_code\n  authorize_url: https://dashboard.viralnote.app/oauth/authorize\n  scopes:\n  - posts:read\n  - posts:write\n  - posts:publish\n  - comments:read\n  - comments:reply\n  - comments:moderate\n  - analytics:read\n  - webhooks:manage\n  - credits:read\n  - credits:write\n  how_to_obtain: Register the client via POST https://dashboard.viralnote.app/api/mcp/oauth/register, then have the user authorize at the authorize\n    URL and exchange the code at https://dashboard.viralnote.app/api/mcp/oauth/token.\ndocs: https://www.viralnote.app/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/viralnote-app/authentication/viralnote-app-authentication.yml
summary_line: 3 schemes
tags:
- Artificial Intelligence
- Social Media
- Scheduler
- Marketing
- Automation
---
