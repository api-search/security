---
anonymous_access: false
api_key_in: []
api_specs:
- filename: voygr-core-api-openapi.yml
  format: yaml
  label: VOYGR Places API
  slug: voygr-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voygr/openapi/voygr-core-api-openapi.yml
- filename: voygr-calls-api-openapi.yml
  format: yaml
  label: VOYGR PlaceCall API
  slug: voygr-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voygr/openapi/voygr-calls-api-openapi.yml
- filename: voygr-sub-accounts-api-openapi.yml
  format: yaml
  label: VOYGR Sub-Accounts API
  slug: voygr-sub-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voygr/openapi/voygr-sub-accounts-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: VOYGR Authentication
name_suffix: Authentication
oauth_flows: []
overview: VOYGR declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: VOYGR
provider_slug: voygr
scheme_count: 2
schemes:
- applies_to: REST
  id: ApiKeyAuth
  in: header
  key_prefix: pk_live_
  name: X-API-Key
  public_operations:
  - get_pricing_v1_pricing_get
  - signup_signup_post
  - verify_signup_signup_verify_post
  type: apiKey
- applies_to:
  - https://api.voygr.tech/mcp
  - https://api.voygr.tech/places/mcp
  authorization_server: https://clerk.voygr.tech
  flows:
  - authorization_code
  - urn:ietf:params:oauth:grant-type:device_code
  id: mcp-oauth
  pkce:
  - S256
  scopes:
  - calls:place
  - places:read
  - offline_access
  source: https://clerk.voygr.tech/.well-known/oauth-authorization-server
  type: oauth2
slug: voygr-authentication
source_filename: voygr-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://api.voygr.tech/openapi.json\n- https://api.voygr.tech/docs/authentication/\n- https://api.voygr.tech/.well-known/oauth-protected-resource\n- https://api.voygr.tech/llms-full.txt\ndocs: https://api.voygr.tech/docs/authentication/\nsummary: REST uses one API key in the X-API-Key header, declared in the OpenAPI and applied document-wide. The two\n  MCP servers use OAuth sign-in.\nschemes:\n- id: ApiKeyAuth\n  type: apiKey\n  in: header\n  name: X-API-Key\n  key_prefix: pk_live_\n  applies_to: REST\n  public_operations:\n  - get_pricing_v1_pricing_get\n  - signup_signup_post\n  - verify_signup_signup_verify_post\n- id: mcp-oauth\n  type: oauth2\n  applies_to:\n  - https://api.voygr.tech/mcp\n  - https://api.voygr.tech/places/mcp\n  authorization_server: https://clerk.voygr.tech\n  flows:\n  - authorization_code\n  - urn:ietf:params:oauth:grant-type:device_code\n  pkce:\n  - S256\n  scopes:\n  - calls:place\n  - places:read\n\
  \  - offline_access\n  source: https://clerk.voygr.tech/.well-known/oauth-authorization-server\nissuance:\n  self_serve: true\n  url: https://api.voygr.tech/account\n  agent_signup: POST /signup with delivery \"code\" emails a 6-digit code; POST /signup/verify swaps it for the key.\n    If the address already has an account, its key is replaced.\nrecovery: https://api.voygr.tech/recover\nfailure_modes:\n- status: 401\n  meaning: The header is missing, or the key is wrong or inactive.\n- status: 403\n  meaning: The key lacks access to this operation.\n"
source_yaml_url: https://artifacts.apis.io/voygr/authentication/voygr-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Location Intelligence
- POI
- Data Enrichment
- Data Validation
- Geospatial
- Places
- AI Agents
- Agent Skills
- Voice AI
- Telephony
- Outbound Calls
- Business Validation
- Y Combinator
- Lead Generation
- MCP
---
