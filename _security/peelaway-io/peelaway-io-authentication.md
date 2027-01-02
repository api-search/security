---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: peelaway-io-account-api-openapi.yml
  format: yaml
  label: Peelaway Account API
  slug: peelaway-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-account-api-openapi.yml
- filename: peelaway-io-auth-api-openapi.yml
  format: yaml
  label: Peelaway Auth API
  slug: peelaway-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-auth-api-openapi.yml
- filename: peelaway-io-billing-api-openapi.yml
  format: yaml
  label: Peelaway Billing API
  slug: peelaway-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-billing-api-openapi.yml
- filename: peelaway-io-dashboard-api-openapi.yml
  format: yaml
  label: Peelaway Dashboard API
  slug: peelaway-io-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-dashboard-api-openapi.yml
- filename: peelaway-io-drafts-api-openapi.yml
  format: yaml
  label: Peelaway Drafts API
  slug: peelaway-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-drafts-api-openapi.yml
- filename: peelaway-io-keys-api-openapi.yml
  format: yaml
  label: Peelaway Keys API
  slug: peelaway-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-keys-api-openapi.yml
- filename: peelaway-io-mcp-api-openapi.yml
  format: yaml
  label: Peelaway MCP API
  slug: peelaway-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-mcp-api-openapi.yml
- filename: peelaway-io-measurement-api-openapi.yml
  format: yaml
  label: Peelaway Measurement API
  slug: peelaway-io-measurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-measurement-api-openapi.yml
- filename: peelaway-io-process-api-openapi.yml
  format: yaml
  label: Peelaway Process API
  slug: peelaway-io-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-process-api-openapi.yml
- filename: peelaway-io-profile-api-openapi.yml
  format: yaml
  label: Peelaway Profile API
  slug: peelaway-io-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-profile-api-openapi.yml
- filename: peelaway-io-profiles-api-openapi.yml
  format: yaml
  label: Peelaway Profiles API
  slug: peelaway-io-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-profiles-api-openapi.yml
- filename: peelaway-io-safety-api-openapi.yml
  format: yaml
  label: Peelaway Safety API
  slug: peelaway-io-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-safety-api-openapi.yml
- filename: peelaway-io-shares-api-openapi.yml
  format: yaml
  label: Peelaway Shares API
  slug: peelaway-io-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-shares-api-openapi.yml
- filename: peelaway-io-style-catalog-api-openapi.yml
  format: yaml
  label: Peelaway Style Catalog API
  slug: peelaway-io-style-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-style-catalog-api-openapi.yml
- filename: peelaway-io-webhooks-api-openapi.yml
  format: yaml
  label: Peelaway Webhooks API
  slug: peelaway-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Peelaway Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Peelaway secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Peelaway
provider_slug: peelaway-io
scheme_count: 3
schemes:
- description: API key (pk_...) — issued from the dashboard or self-served via POST /api/keys.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/peelaway-io-openapi.yml
  type: http
- description: OAuth 2.1 authorization for the canonical Peelaway MCP resource, with S256 PKCE and resource-bound access tokens.
  flows:
  - authorizationUrl: https://api.peelaway.io/auth/oauth2/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://api.peelaway.io/auth/oauth2/token
  name: mcpOAuth
  sources:
  - openapi/peelaway-io-openapi.yml
  type: oauth2
- description: Session cookie issued by /auth/sign-up/email or /auth/sign-in/email. Resend the exact Set-Cookie value you received (over HTTPS the cookie name may carry a __Secure- prefix).
  in: cookie
  name: sessionCookie
  parameter: better-auth.session_token
  sources:
  - openapi/peelaway-io-openapi.yml
  type: apiKey
slug: peelaway-io-authentication
source_filename: peelaway-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/peelaway-io-openapi.yml\n- https://peelaway.io/docs\n- https://api.peelaway.io/SKILL.md\n- https://api.peelaway.io/.well-known/oauth-authorization-server/auth\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - cookie\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key (pk_...) — issued from the dashboard or self-served via POST /api/keys.\n  sources:\n  - openapi/peelaway-io-openapi.yml\n- name: mcpOAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.peelaway.io/auth/oauth2/authorize\n    tokenUrl: https://api.peelaway.io/auth/oauth2/token\n    scopes: 1\n  description: OAuth 2.1 authorization for the canonical Peelaway MCP resource, with S256 PKCE and resource-bound access tokens.\n  sources:\n  - openapi/peelaway-io-openapi.yml\n- name: sessionCookie\n  type: apiKey\n  in:\
  \ cookie\n  parameter: better-auth.session_token\n  description: Session cookie issued by /auth/sign-up/email or /auth/sign-in/email. Resend the exact Set-Cookie value you received (over HTTPS\n    the cookie name may carry a __Secure- prefix).\n  sources:\n  - openapi/peelaway-io-openapi.yml\ndocs: https://peelaway.io/docs\nkey_prefix: pk_\nkey_provisioning: Create a revocable pk_ key in the dashboard, or over HTTP with POST /api/keys after email or billing verification (403 code\n  email_unverified before). The key is returned once. Revoke with DELETE /api/keys/{id}.\noauth:\n  authorization_server_metadata: https://api.peelaway.io/.well-known/oauth-authorization-server/auth\n  protected_resource_metadata: https://mcp.peelaway.io/.well-known/oauth-protected-resource/mcp\n  issuer: https://api.peelaway.io/auth\n  pkce:\n  - S256\n  grant_types:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n  dynamic_client_registration: https://api.peelaway.io/auth/oauth2/register\n\
  \  dpop_supported: true\n  note: MCP clients use discovery-driven OAuth; clients without MCP OAuth send a pk_ key as Bearer.\n"
source_yaml_url: https://artifacts.apis.io/peelaway-io/authentication/peelaway-io-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Image Editing
- Generative AI
- Background Removal
- Object Removal
- MCP
- Image Processing
- Webhook
---
