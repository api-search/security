---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hirepick-io-openapi-generated.yml
  format: yaml
  label: HirePick REST API
  slug: hirepick-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hirepick-io/openapi/_ae-authored/hirepick-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: HirePick Authentication
name_suffix: Authentication
oauth_flows: []
overview: HirePick declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: HirePick
provider_slug: hirepick-io
scheme_count: 3
schemes:
- applies_to:
  - REST API
  - webhook subscriptions
  format: 'Authorization: Bearer hp_live_your_key'
  header: Authorization
  in: header
  key_prefix: hp_live_
  lifecycle: Keys unused for 90 days are flagged; revocation takes effect immediately; a key stops working when its creator is no longer an owner or admin.
  name: apiKeyBearer
  scheme: bearer
  scoping: All positions or One position, chosen when the key is created
  type: http
- applies_to:
  - MCP server
  flows:
    authorizationCode:
      authorizationUrl: https://api.hirepick.io/api/oauth/authorize
      refreshUrl: https://api.hirepick.io/api/oauth/token
      scopes:
        mcp: Access the HirePick MCP server as the owner or admin who approved the assistant
      tokenUrl: https://api.hirepick.io/api/oauth/token
  metadata: https://api.hirepick.io/.well-known/oauth-authorization-server
  name: mcpOAuth
  pkce: S256
  registration_endpoint: https://api.hirepick.io/api/oauth/register
  revocation_endpoint: https://api.hirepick.io/api/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
- algorithm: HMAC-SHA256
  applies_to:
  - Settings webhooks (outbound)
  format: sha256=<hex>
  header: X-HirePick-Signature
  name: webhookSignature
  type: hmac
slug: hirepick-io-authentication
source_filename: hirepick-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://hirepick.io/docs/api\ndocs: https://hirepick.io/docs/api#authentication\nsummary: REST and webhook-subscription requests use an API key sent as a Bearer token (keys prefixed hp_live_), created by an organization owner or admin under Settings -> Integrations and scoped to all positions or one position. The MCP server uses OAuth 2.1 authorization code with PKCE (S256), dynamic client registration and the single scope mcp. API keys are not accepted in the URL or query string; a missing, invalid or revoked key returns 401 and a key used with the wrong interface returns 403.\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer hp_live_your_key'\n  key_prefix: hp_live_\n  applies_to:\n  - REST API\n  - webhook subscriptions\n  scoping: All positions or One position, chosen when the key is created\n  lifecycle: Keys unused for 90 days are flagged;\
  \ revocation takes effect immediately; a key stops working when its creator is no longer an owner or admin.\n- name: mcpOAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.hirepick.io/api/oauth/authorize\n      tokenUrl: https://api.hirepick.io/api/oauth/token\n      refreshUrl: https://api.hirepick.io/api/oauth/token\n      scopes:\n        mcp: Access the HirePick MCP server as the owner or admin who approved the assistant\n  pkce: S256\n  registration_endpoint: https://api.hirepick.io/api/oauth/register\n  revocation_endpoint: https://api.hirepick.io/api/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  metadata: https://api.hirepick.io/.well-known/oauth-authorization-server\n  applies_to:\n  - MCP server\n- name: webhookSignature\n  type: hmac\n  header: X-HirePick-Signature\n  algorithm: HMAC-SHA256\n  format: sha256=<hex>\n  applies_to:\n  - Settings webhooks (outbound)\n"
source_yaml_url: https://artifacts.apis.io/hirepick-io/authentication/hirepick-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Hiring
- Recruiting
- AI Interviews
- CV Screening
- Human Resources
- MCP
- Webhook
---
