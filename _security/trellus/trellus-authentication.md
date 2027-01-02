---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trellus-bootstrap-api-openapi.yml
  format: yaml
  label: Trellus Bootstrap API
  slug: trellus-bootstrap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-bootstrap-api-openapi.yml
- filename: trellus-get-audio-links-api-openapi.yml
  format: yaml
  label: Trellus Get Audio Links API
  slug: trellus-get-audio-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-get-audio-links-api-openapi.yml
- filename: trellus-metric-details-v7-api-openapi.yml
  format: yaml
  label: Trellus Metric Details V7 API
  slug: trellus-metric-details-v7-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-metric-details-v7-api-openapi.yml
- filename: trellus-session-api-openapi.yml
  format: yaml
  label: Trellus Session API
  slug: trellus-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-session-api-openapi.yml
- filename: trellus-session-list-v6-api-openapi.yml
  format: yaml
  label: Trellus Session List V6 API
  slug: trellus-session-list-v6-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-session-list-v6-api-openapi.yml
- filename: trellus-visible-api-openapi.yml
  format: yaml
  label: Trellus Visible API
  slug: trellus-visible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-visible-api-openapi.yml
auth_types: []
description: Authentication and readable scope
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Trellus Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trellus declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Trellus
provider_slug: trellus
scheme_count: 3
schemes:
- evidence: Send your API key as a Bearer token and check which users and calls it can read.
  header: Authorization
  how_to_obtain: Use the API key belonging to your Trellus user. In Trellus, open Settings → Integrations → API (the Call Data API page) to copy your own key.
  location: header
  name: Bearer
  type: http-bearer
- authorization_url: https://mcp.trellus.ai/oauth/authorize
  docs: https://www.trellus.ai/developers/mcp
  dynamic_client_registration: true
  evidence: https://mcp.trellus.ai/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  name: Trellus MCP OAuth
  pkce: S256
  scopes:
  - rpt:read
  - vcc:read
  - vcc:write
  surface: https://mcp.trellus.ai/rpt/mcp
  token_url: https://mcp.trellus.ai/oauth/token
  type: oauth2
- docs: https://www.trellus.ai/developers/dialer-sdk
  name: Dialer SDK session mint
  note: Backend uses a Team Admin API key to mint short-lived, origin-bound browser sessions for reps.
  surface: https://fde.trellus.ai/v1/dialer-sdk/auth/mint
  type: http-bearer
slug: trellus-authentication
source_filename: trellus-authentication.yml
source_heading: Authentication Profile
source_url: https://www.trellus.ai/developers/api/authentication
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.trellus.ai/developers/api/authentication\nsources:\n- https://www.trellus.ai/developers/api/authentication\n- https://www.trellus.ai/getting-started\n- https://www.trellus.ai/call-center-ai\n- https://www.trellus.ai/developers/dialer-sdk/quickstart\ndescription: Authentication and readable scope\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Send your API key as a Bearer token and check which users and calls it can read.\n  location: header\n  header: Authorization\n  how_to_obtain: Use the API key belonging to your Trellus user. In Trellus, open Settings → Integrations → API (the Call Data API page) to copy\n    your own key.\n- type: oauth2\n  name: Trellus MCP OAuth\n  surface: https://mcp.trellus.ai/rpt/mcp\n  flows:\n  - authorization_code\n  pkce: S256\n  dynamic_client_registration: true\n  authorization_url: https://mcp.trellus.ai/oauth/authorize\n\
  \  token_url: https://mcp.trellus.ai/oauth/token\n  scopes:\n  - rpt:read\n  - vcc:read\n  - vcc:write\n  evidence: https://mcp.trellus.ai/.well-known/oauth-authorization-server\n  docs: https://www.trellus.ai/developers/mcp\n- type: http-bearer\n  name: Dialer SDK session mint\n  surface: https://fde.trellus.ai/v1/dialer-sdk/auth/mint\n  note: Backend uses a Team Admin API key to mint short-lived, origin-bound browser sessions for reps.\n  docs: https://www.trellus.ai/developers/dialer-sdk\ndocs: https://www.trellus.ai/developers/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/trellus/authentication/trellus-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Sales
- Sales Dialer
- Telephony
- Call Analytics
- Conversation Intelligence
- AI Coaching
- MCP
- Webhook
- SDK
---
