---
anonymous_access: false
api_key_in: []
api_specs:
- filename: postmax-io-automations-api-openapi.yml
  format: yaml
  label: PostMax Automations API
  slug: postmax-io-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-automations-api-openapi.yml
- filename: postmax-io-clipping-jobs-api-openapi.yml
  format: yaml
  label: PostMax Clipping jobs API
  slug: postmax-io-clipping-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-clipping-jobs-api-openapi.yml
- filename: postmax-io-clips-and-media-api-openapi.yml
  format: yaml
  label: PostMax Clips and media API
  slug: postmax-io-clips-and-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-clips-and-media-api-openapi.yml
- filename: postmax-io-posts-api-openapi.yml
  format: yaml
  label: PostMax Posts API
  slug: postmax-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-posts-api-openapi.yml
- filename: postmax-io-webhooks-api-openapi.yml
  format: yaml
  label: PostMax Webhooks API
  slug: postmax-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-webhooks-api-openapi.yml
- filename: postmax-io-workspace-api-openapi.yml
  format: yaml
  label: PostMax Workspace API
  slug: postmax-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-workspace-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PostMax Authentication
name_suffix: Authentication
oauth_flows: []
overview: PostMax secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PostMax
provider_slug: postmax-io
scheme_count: 2
schemes:
- applies_to: REST API https://postmax.io/api/v1 only
  browser_use: Requests from a web page on another site are refused (403 INVALID_ORIGIN); requests carrying cookies are refused (400 INTEGRATION_COOKIE_NOT_ALLOWED).
  description: A developer key (pmk_…) from Settings → Assistants & API → Developer keys.
  issued_by: Workspace owners and admins, Settings → Assistants & API → Developer keys
  key_prefix: pmk_
  lifetime: 1 to 90 days, 30 by default
  limits: Each person can have 20 active keys per workspace.
  name: developerKey
  scheme: bearer
  sources:
  - openapi/postmax-io-openapi.yml
  type: http
- applies_to: MCP server https://postmax.io/api/mcp
  authorization_url: https://postmax.io/integrations/authorize
  flows:
  - authorization_code
  - refresh_token
  name: mcpOAuth
  pkce: S256
  registration_url: https://postmax.io/api/integrations/oauth/register
  revocation_url: https://postmax.io/api/integrations/oauth/revoke
  sources:
  - https://postmax.io/api/.well-known/oauth-authorization-server
  - https://postmax.io/.well-known/oauth-protected-resource/api/mcp
  - https://postmax.io/developers/mcp
  token_url: https://postmax.io/api/integrations/oauth/token
  type: oauth2
slug: postmax-io-authentication
source_filename: postmax-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://postmax.io/developers/api\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: developerKey\n  type: http\n  scheme: bearer\n  description: A developer key (pmk_…) from Settings → Assistants & API → Developer keys.\n  sources:\n  - openapi/postmax-io-openapi.yml\n  key_prefix: pmk_\n  issued_by: Workspace owners and admins, Settings → Assistants & API → Developer keys\n  lifetime: 1 to 90 days, 30 by default\n  limits: Each person can have 20 active keys per workspace.\n  browser_use: Requests from a web page on another site are refused (403 INVALID_ORIGIN); requests carrying cookies are refused (400 INTEGRATION_COOKIE_NOT_ALLOWED).\n  applies_to: REST API https://postmax.io/api/v1 only\n- name: mcpOAuth\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_url: https://postmax.io/integrations/authorize\n  token_url: https://postmax.io/api/integrations/oauth/token\n\
  \  registration_url: https://postmax.io/api/integrations/oauth/register\n  revocation_url: https://postmax.io/api/integrations/oauth/revoke\n  applies_to: MCP server https://postmax.io/api/mcp\n  sources:\n  - https://postmax.io/api/.well-known/oauth-authorization-server\n  - https://postmax.io/.well-known/oauth-protected-resource/api/mcp\n  - https://postmax.io/developers/mcp\ndocs: https://postmax.io/developers/api\n"
source_yaml_url: https://artifacts.apis.io/postmax-io/authentication/postmax-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Video
- Clipping
- Social Media
- Scheduling
- Content Repurposing
- Artificial Intelligence
- MCP
---
