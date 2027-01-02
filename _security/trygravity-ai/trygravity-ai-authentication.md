---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trygravity-ai-ads-api-openapi.yml
  format: yaml
  label: Gravity Ads API
  slug: trygravity-ai-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trygravity-ai/openapi/trygravity-ai-ads-api-openapi.yml
- filename: trygravity-ai-health-api-openapi.yml
  format: yaml
  label: Gravity Health API
  slug: trygravity-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trygravity-ai/openapi/trygravity-ai-health-api-openapi.yml
auth_types: []
description: Gravity authenticates API requests using API keys.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Gravity Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gravity declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Gravity
provider_slug: trygravity-ai
scheme_count: 3
schemes:
- evidence: 'Every Gravity API authenticates with an API key in `X-API-Key` or `Authorization: Bearer <key>`.'
  header: X-API-Key
  how_to_obtain: Copy the key from Settings → Organization (or Settings → API Key card for AI platforms).
  location: header
  name: X-API-Key
  type: apiKey
- evidence: 'Every Gravity API authenticates with an API key in `X-API-Key` or `Authorization: Bearer <key>`.'
  header: Authorization
  how_to_obtain: Copy the key from Settings → Organization (or Settings → API Key card for AI platforms).
  location: header
  name: Authorization
  type: http-bearer
- authorization_url: https://platform.trygravity.ai/oauth/authorize
  device_authorization_url: https://platform.trygravity.ai/oauth/device_authorization
  evidence: 'https://platform.trygravity.ai/.well-known/oauth-authorization-server (HTTP 200, probed 2026-12-24); docs: the Claude connector signs in with no key.'
  flows:
  - authorization_code (PKCE S256)
  - refresh_token
  - device_code
  - token-exchange
  name: Gravity OAuth (dashboard MCP / Claude connector)
  registration_url: https://platform.trygravity.ai/oauth/register
  scopes:
  - read
  - write
  - spend
  - admin
  token_url: https://platform.trygravity.ai/oauth/token
  type: oauth2
slug: trygravity-ai-authentication
source_filename: trygravity-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.trygravity.com/api-reference/api-keys.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.trygravity.com/api-reference/api-keys.md\nsources:\n- https://docs.trygravity.com/api-reference/api-keys.md\n- https://docs.trygravity.com/advertisers/quickstart.md\n- https://docs.trygravity.com/ai-platforms/quickstart.md\n- https://platform.trygravity.ai/.well-known/oauth-authorization-server\n- https://docs.trygravity.com/ai-platforms/inference.md\ndescription: Gravity authenticates API requests using API keys.\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Every Gravity API authenticates with an API key in `X-API-Key` or `Authorization: Bearer <key>`.'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Copy the key from Settings → Organization (or Settings → API Key card for AI platforms).\n- type: http-bearer\n  name: Authorization\n  evidence: 'Every Gravity API authenticates with an API key in `X-API-Key` or `Authorization: Bearer <key>`.'\n\
  \  location: header\n  header: Authorization\n  how_to_obtain: Copy the key from Settings → Organization (or Settings → API Key card for AI platforms).\n- type: oauth2\n  name: Gravity OAuth (dashboard MCP / Claude connector)\n  flows:\n  - authorization_code (PKCE S256)\n  - refresh_token\n  - device_code\n  - token-exchange\n  authorization_url: https://platform.trygravity.ai/oauth/authorize\n  token_url: https://platform.trygravity.ai/oauth/token\n  device_authorization_url: https://platform.trygravity.ai/oauth/device_authorization\n  registration_url: https://platform.trygravity.ai/oauth/register\n  scopes:\n  - read\n  - write\n  - spend\n  - admin\n  evidence: 'https://platform.trygravity.ai/.well-known/oauth-authorization-server (HTTP 200, probed 2026-12-24); docs: the Claude connector signs in with no key.'\nnote: 'API keys (X-API-Key or Authorization: Bearer) for every REST API. The dashboard MCP host also publishes RFC 8414 authorization-server and RFC 9728 protected-resource\
  \ metadata for OAuth sign-in.'\ndocs: https://docs.trygravity.com/api-reference/api-keys.md\nkey_types:\n- name: Legacy\n  prefix: null\n  access: Full access to the account. One per account.\n- name: Scoped live\n  prefix: gk_live_\n  access: Only the scopes you pick.\n- name: Scoped test\n  prefix: gk_test_\n  access: Only read, conversions, or serve. Never bills, spends, or records.\n- name: Inference key\n  prefix: gr_inf_\n  access: Inference API only; do not reuse the ads API key.\n  source: https://docs.trygravity.com/ai-platforms/inference.md\n"
source_yaml_url: https://artifacts.apis.io/trygravity-ai/authentication/trygravity-ai-authentication.yml
summary_line: 3 schemes
tags:
- Advertising
- Ad Network
- Artificial Intelligence
- Contextual Advertising
- Conversational AI
- Monetization
- MCP
- Agents
---
