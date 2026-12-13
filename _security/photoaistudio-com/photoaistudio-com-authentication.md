---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: photoaistudio-com-account-api-openapi.yml
  format: yaml
  label: AI Photo Studio Account API
  slug: photoaistudio-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoaistudio-com/openapi/photoaistudio-com-account-api-openapi.yml
- filename: photoaistudio-com-commerce-api-openapi.yml
  format: yaml
  label: AI Photo Studio Commerce API
  slug: photoaistudio-com-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoaistudio-com/openapi/photoaistudio-com-commerce-api-openapi.yml
- filename: photoaistudio-com-discovery-api-openapi.yml
  format: yaml
  label: AI Photo Studio Discovery API
  slug: photoaistudio-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoaistudio-com/openapi/photoaistudio-com-discovery-api-openapi.yml
- filename: photoaistudio-com-generation-api-openapi.yml
  format: yaml
  label: AI Photo Studio Generation API
  slug: photoaistudio-com-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoaistudio-com/openapi/photoaistudio-com-generation-api-openapi.yml
- filename: photoaistudio-com-mcp-api-openapi.yml
  format: yaml
  label: AI Photo Studio MCP API
  slug: photoaistudio-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoaistudio-com/openapi/photoaistudio-com-mcp-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: AI Photo Studio Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: AI Photo Studio secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: AI Photo Studio
provider_slug: photoaistudio-com
scheme_count: 3
schemes:
- description: 'Bearer credential. Use a per-user API key (pa_sk_) created at https://www.photoaistudio.com/api-keys, an OAuth 2.1 access token (pa_at_) from /api/oauth/token, or a shared partner token together with X-Buyer-Email. Send as: Authorization: Bearer <token>.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/photoaistudio-com-openapi.yml
  type: http
- description: Email of the end user the agent is acting for. Users are auto-created.
  in: header
  name: buyerEmail
  parameter: X-Buyer-Email
  sources:
  - openapi/photoaistudio-com-openapi.yml
  type: apiKey
- description: OAuth 2.1 authorization code flow with PKCE. Used by remote MCP clients. Discover the endpoints at /.well-known/oauth-authorization-server and the protected resource at /.well-known/oauth-protected-resource.
  flows:
  - authorizationUrl: https://www.photoaistudio.com/api/oauth/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://www.photoaistudio.com/api/oauth/token
  name: oauth2
  sources:
  - openapi/photoaistudio-com-openapi.yml
  type: oauth2
slug: photoaistudio-com-authentication
source_filename: photoaistudio-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/photoaistudio-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Bearer credential. Use a per-user API key (pa_sk_) created at https://www.photoaistudio.com/api-keys,\n    an OAuth 2.1 access token (pa_at_) from /api/oauth/token, or a shared partner token together\n    with X-Buyer-Email. Send as: Authorization: Bearer <token>.'\n  sources:\n  - openapi/photoaistudio-com-openapi.yml\n- name: buyerEmail\n  type: apiKey\n  in: header\n  parameter: X-Buyer-Email\n  description: Email of the end user the agent is acting for. Users are auto-created.\n  sources:\n  - openapi/photoaistudio-com-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.photoaistudio.com/api/oauth/authorize\n    tokenUrl:\
  \ https://www.photoaistudio.com/api/oauth/token\n    scopes: 2\n  description: OAuth 2.1 authorization code flow with PKCE. Used by remote MCP clients. Discover\n    the endpoints at /.well-known/oauth-authorization-server and the protected resource at /.well-known/oauth-protected-resource.\n  sources:\n  - openapi/photoaistudio-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/photoaistudio-com/authentication/photoaistudio-com-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Artificial Intelligence
- Photos
- Image Generation
- Video
- Marketing
---
