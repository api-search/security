---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: autoclipper-live-clips-api-openapi.yml
  format: yaml
  label: Autoclipper Clips API
  slug: autoclipper-live-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-clips-api-openapi.yml
- filename: autoclipper-live-community-library-api-openapi.yml
  format: yaml
  label: Autoclipper Community Library API
  slug: autoclipper-live-community-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-community-library-api-openapi.yml
- filename: autoclipper-live-cpm-api-openapi.yml
  format: yaml
  label: Autoclipper CPM API
  slug: autoclipper-live-cpm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-cpm-api-openapi.yml
- filename: autoclipper-live-library-api-openapi.yml
  format: yaml
  label: Autoclipper Library API
  slug: autoclipper-live-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-library-api-openapi.yml
- filename: autoclipper-live-link-api-openapi.yml
  format: yaml
  label: Autoclipper Link API
  slug: autoclipper-live-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-link-api-openapi.yml
- filename: autoclipper-live-networking-cortes-api-openapi.yml
  format: yaml
  label: Autoclipper Networking Cortes API
  slug: autoclipper-live-networking-cortes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-networking-cortes-api-openapi.yml
- filename: autoclipper-live-projects-api-openapi.yml
  format: yaml
  label: Autoclipper Projects API
  slug: autoclipper-live-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-projects-api-openapi.yml
- filename: autoclipper-live-short-links-api-openapi.yml
  format: yaml
  label: Autoclipper Short Links API
  slug: autoclipper-live-short-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-short-links-api-openapi.yml
- filename: autoclipper-live-templates-api-openapi.yml
  format: yaml
  label: Autoclipper Templates API
  slug: autoclipper-live-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-templates-api-openapi.yml
- filename: autoclipper-live-usage-api-openapi.yml
  format: yaml
  label: Autoclipper Usage API
  slug: autoclipper-live-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-usage-api-openapi.yml
- filename: autoclipper-live-webhooks-api-openapi.yml
  format: yaml
  label: Autoclipper Webhooks API
  slug: autoclipper-live-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Autoclipper Authentication
name_suffix: Authentication
oauth_flows: []
overview: Autoclipper secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Autoclipper
provider_slug: autoclipper-live
scheme_count: 3
schemes:
- description: 'API Key authentication. Use format: ''API-Key YOUR_API_KEY'''
  in: header
  name: ApiKeyAuth
  parameter: Authorization
  sources:
  - openapi/autoclipper-live-openapi.yml
  type: apiKey
- description: 'Partner authentication for Networking Cortes integration. Requires two headers: `Authorization: Bearer <key_id>` to identify the partner, and `X-Signature: sha256=<hmac>` (HMAC-SHA256 of the raw request body with the shared secret) to verify authenticity. Both headers are required for all POST endpoints. GET endpoints require the Bearer header only.'
  name: PartnerAuth
  scheme: bearer
  sources:
  - openapi/autoclipper-live-openapi.yml
  type: http
- authorization_server: https://api.autoclipper.live/integrations/clips/oauth/authorization-server
  description: Authorization uses OAuth 2.1 with PKCE and dynamic client registration.
  dynamic_client_registration: true
  flows:
  - authorizationCode
  name: ClipsMcpOAuth
  pkce: S256
  protected_resource_metadata: https://api.autoclipper.live/.well-known/oauth-protected-resource/integrations/clips/mcp
  scopes:
  - clips
  - clips:read
  sources:
  - https://api.autoclipper.live/integrations/clips/docs
  surface: MCP server https://api.autoclipper.live/integrations/clips/mcp
  type: oauth2
slug: autoclipper-live-authentication
source_filename: autoclipper-live-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/autoclipper-live-openapi.yml\n- https://www.postman.com/autoclipper/autoclipper-api/overview\n- https://api.autoclipper.live/integrations/clips/docs\n- https://api.autoclipper.live/.well-known/oauth-protected-resource/integrations/clips/mcp\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'API Key authentication. Use format: ''API-Key YOUR_API_KEY'''\n  sources:\n  - openapi/autoclipper-live-openapi.yml\n- name: PartnerAuth\n  type: http\n  scheme: bearer\n  description: 'Partner authentication for Networking Cortes integration. Requires two headers: `Authorization: Bearer <key_id>` to identify the partner, and `X-Signature: sha256=<hmac>` (HMAC-SHA256 of\n    the raw request body with the shared secret) to verify authenticity. Both headers are required for all POST endpoints. GET\
  \ endpoints require the Bearer header only.'\n  sources:\n  - openapi/autoclipper-live-openapi.yml\n- name: ClipsMcpOAuth\n  type: oauth2\n  surface: MCP server https://api.autoclipper.live/integrations/clips/mcp\n  flows:\n  - authorizationCode\n  pkce: S256\n  dynamic_client_registration: true\n  authorization_server: https://api.autoclipper.live/integrations/clips/oauth/authorization-server\n  protected_resource_metadata: https://api.autoclipper.live/.well-known/oauth-protected-resource/integrations/clips/mcp\n  scopes:\n  - clips\n  - clips:read\n  description: Authorization uses OAuth 2.1 with PKCE and dynamic client registration.\n  sources:\n  - https://api.autoclipper.live/integrations/clips/docs\ndocs: https://www.postman.com/autoclipper/autoclipper-api/overview\nnotes: REST API keys are created in the Autoclipper app (https://app.autoclipper.live/api-keys) on a plan that includes API access; the pricing page lists API access as \"On request\" on paid plans. A separate\n  OAuth\
  \ authorization server at https://api.autoclipper.live serves a blog MCP resource (scopes blog:*), advertised at /.well-known/oauth-protected-resource.\n"
source_yaml_url: https://artifacts.apis.io/autoclipper-live/authentication/autoclipper-live-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Video
- Artificial Intelligence
- Video Editing
- Short-Form Video
- Content Creation
- Social Media
- MCP
---
