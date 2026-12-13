---
anonymous_access: false
api_key_in: []
api_specs:
- filename: openmart-openapi-generated.yml
  format: yaml
  label: Openmart External API
  slug: openmart-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmart/openapi/_ae-authored/openmart-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Openmart Authentication
name_suffix: Authentication
oauth_flows: []
overview: Openmart declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Openmart
provider_slug: openmart
scheme_count: 3
schemes:
- applies_to: https://api.openmart.ai
  format: 'Authorization: Bearer <your_api_key>'
  header: Authorization
  key_management: Sign in to your Openmart account, go to the API management page, create a new API token.
  name: bearerAuth
  quote: 'We recommend sending your API key as Authorization: Bearer <your_api_key> .'
  scheme: bearer
  type: http
- applies_to: https://api.openmart.ai
  header: X-API-Key
  in: header
  name: apiKeyHeader
  quote: 'If your current integration already uses X-API-Key: <your_api_key> , it will continue to work.'
  status: legacy-supported
  type: apiKey
- applies_to: https://api.openmart.ai/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://hmeigaqpfpoqhfhylxgb.supabase.co/auth/v1/oauth/authorize
      scopes:
        openid: OpenID Connect sign-in (the only scope the protected resource advertises)
      tokenUrl: https://hmeigaqpfpoqhfhylxgb.supabase.co/auth/v1/oauth/token
  method: probed
  name: mcpOAuth
  pkce:
  - S256
  - plain
  source: https://api.openmart.ai/.well-known/oauth-protected-resource/mcp
  type: oauth2
slug: openmart-authentication
source_filename: openmart-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://app.openmart.com/api-docs/quickstart\ndocs: https://app.openmart.com/api-docs/quickstart\nsummary: API keys are created on the API management page of an Openmart account and sent as a Bearer token; the legacy X-API-Key header still works. The remote MCP endpoint is protected by OAuth 2.0 (authorization code + PKCE) against a Supabase-hosted authorization server.\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer <your_api_key>'\n  quote: 'We recommend sending your API key as Authorization: Bearer <your_api_key> .'\n  key_management: 'Sign in to your Openmart account, go to the API management page, create a new API token.'\n  applies_to: https://api.openmart.ai\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  header: X-API-Key\n  quote: 'If your current integration already uses X-API-Key: <your_api_key> , it will continue to work.'\n  status:\
  \ legacy-supported\n  applies_to: https://api.openmart.ai\n- name: mcpOAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://hmeigaqpfpoqhfhylxgb.supabase.co/auth/v1/oauth/authorize\n      tokenUrl: https://hmeigaqpfpoqhfhylxgb.supabase.co/auth/v1/oauth/token\n      scopes:\n        openid: OpenID Connect sign-in (the only scope the protected resource advertises)\n  pkce: [S256, plain]\n  applies_to: https://api.openmart.ai/mcp\n  source: https://api.openmart.ai/.well-known/oauth-protected-resource/mcp\n  method: probed\n"
source_yaml_url: https://artifacts.apis.io/openmart/authentication/openmart-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Local Business Data
- Lead Generation
- Data Enrichment
- Sales Intelligence
- B2B Data
- Business Search
---
