---
anonymous_access: false
api_key_in: []
api_specs:
- filename: structured-ai-openapi-generated.yml
  format: yaml
  label: Structured AI Compare Versions API
  slug: compare-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/structured-ai/openapi/_ae-authored/structured-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Structured AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Structured AI declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Structured AI
provider_slug: structured-ai
scheme_count: 3
schemes:
- applies_to: Compare Versions API (https://api.getstructured.ai)
  description: The API is switched on per organization and each key is issued by Structured on request. Keys are per person; view-only members cannot use the API (403). A missing, revoked or orphaned key answers 401.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  source: https://docs.getstructured.ai/compare/compare-versions-api
  type: apiKey
- applies_to: Structured MCP server (https://mcp.getstructured.ai/mcp)
  description: OAuth sign-in with the user's usual Structured login; the server accepts no API key. The protected-resource document names authorization server https://caring-serenade-81.authkit.app (WorkOS AuthKit).
  flows:
  - authorization_code
  name: MCP OAuth
  pkce: S256
  resource_metadata: https://mcp.getstructured.ai/.well-known/oauth-protected-resource/mcp
  scopes:
  - openid
  - profile
  - email
  - offline_access
  source: https://docs.getstructured.ai/connectors/ai-apps/
  type: oauth2
- applies_to: https://dashboard.getstructured.ai/api/mcp
  authorization_endpoint: https://dashboard.getstructured.ai/api/oauth/authorize
  flows:
  - authorization_code
  - refresh_token
  name: Dashboard MCP OAuth
  note: Read from the anonymous RFC 8414 document (200); the endpoints were not called.
  pkce: S256
  registration_endpoint: https://dashboard.getstructured.ai/api/oauth/register
  revocation_endpoint: https://dashboard.getstructured.ai/api/oauth/revoke
  scopes:
  - mcp
  source: https://dashboard.getstructured.ai/.well-known/oauth-authorization-server
  token_endpoint: https://dashboard.getstructured.ai/api/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: structured-ai-authentication
source_filename: structured-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Structured AI authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://docs.getstructured.ai/compare/compare-versions-api\ndocs: https://docs.getstructured.ai/compare/compare-versions-api\ndocs_also:\n- https://docs.getstructured.ai/connectors/ai-apps/\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  applies_to: Compare Versions API (https://api.getstructured.ai)\n  description: The API is switched on per organization and each key is issued by Structured on request. Keys are per person; view-only members cannot use the API (403). A missing, revoked or orphaned key answers 401.\n  source: https://docs.getstructured.ai/compare/compare-versions-api\n- name: MCP OAuth\n  type: oauth2\n  flows: [authorization_code]\n  pkce: S256\n  applies_to: Structured MCP server (https://mcp.getstructured.ai/mcp)\n  description: OAuth sign-in with the user's usual Structured login; the server accepts no API key. The protected-resource\
  \ document names authorization server https://caring-serenade-81.authkit.app (WorkOS AuthKit).\n  resource_metadata: https://mcp.getstructured.ai/.well-known/oauth-protected-resource/mcp\n  scopes: [openid, profile, email, offline_access]\n  source: https://docs.getstructured.ai/connectors/ai-apps/\n- name: Dashboard MCP OAuth\n  type: oauth2\n  flows: [authorization_code, refresh_token]\n  pkce: S256\n  applies_to: https://dashboard.getstructured.ai/api/mcp\n  authorization_endpoint: https://dashboard.getstructured.ai/api/oauth/authorize\n  token_endpoint: https://dashboard.getstructured.ai/api/oauth/token\n  registration_endpoint: https://dashboard.getstructured.ai/api/oauth/register\n  revocation_endpoint: https://dashboard.getstructured.ai/api/oauth/revoke\n  token_endpoint_auth_methods: [none]\n  scopes: [mcp]\n  source: https://dashboard.getstructured.ai/.well-known/oauth-authorization-server\n  note: Read from the anonymous RFC 8414 document (200); the endpoints were not called.\n"
source_yaml_url: https://artifacts.apis.io/structured-ai/authentication/structured-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Construction
- Architecture
- Engineering
- QA/QC
- Drawing Review
- BIM
- Artificial Intelligence
- MCP
---
