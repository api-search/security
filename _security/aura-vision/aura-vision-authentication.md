---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Aura Vision Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aura Vision declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Aura Vision
provider_slug: aura-vision
scheme_count: 3
schemes:
- flow: clientCredentials
  grant_type: client_credentials
  name: oauth2ClientCredentials
  response_fields:
  - access_token
  - token_type
  - expires_in
  scopes: []
  scopes_note: The docs do not publish OAuth scopes; tokens are requested with an audience identifier.
  tokenUrl: null
  token_format: JWT
  token_request_fields:
  - client_id
  - client_secret
  - audience
  - grant_type
  token_url_note: 'POST /oauth/token on a per-customer issuer host: ''The exact issuer URL and audience identifier are provided with your credentials.'''
  type: oauth2
- applies_to: Core REST API (https://api.auravisionlabs.com/v1)
  bearerFormat: JWT
  header: 'Authorization: Bearer <your_token>'
  name: bearerAuth
  scheme: bearer
  type: http
- applies_to: Metrics WebSocket API (wss://ws.auravision.ai)
  description: Present the token once at WebSocket connection time as a ?token= query parameter. Do not include it on individual messages. The token is validated at connection; if it expires mid-session you'll need to reconnect with a fresh one.
  in: query
  name: websocketTokenQuery
  parameter: token
  type: apiKey
slug: aura-vision-authentication
source_filename: aura-vision-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Aura Vision authentication\ngenerated: '2026-12-09'\nmethod: searched\nsource: https://auravision.ai/api/authentication\ndocs: https://auravision.ai/api/authentication\nschemes:\n- name: oauth2ClientCredentials\n  type: oauth2\n  flow: clientCredentials\n  tokenUrl: null\n  token_url_note: \"POST /oauth/token on a per-customer issuer host: 'The exact issuer URL and audience identifier are provided with your credentials.'\"\n  token_request_fields: [client_id, client_secret, audience, grant_type]\n  grant_type: client_credentials\n  token_format: JWT\n  response_fields: [access_token, token_type, expires_in]\n  scopes: []\n  scopes_note: The docs do not publish OAuth scopes; tokens are requested with an audience identifier.\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  applies_to: Core REST API (https://api.auravisionlabs.com/v1)\n  header: 'Authorization: Bearer <your_token>'\n- name: websocketTokenQuery\n  type: apiKey\n  in: query\n  parameter:\
  \ token\n  applies_to: Metrics WebSocket API (wss://ws.auravision.ai)\n  description: \"Present the token once at WebSocket connection time as a ?token= query parameter. Do not include it on individual messages. The token is validated at connection; if it expires mid-session you'll need to reconnect with a fresh one.\"\ncredential_issuance: \"Your client ID, client secret, token issuer URL, and API audience identifier are issued by your Aura Vision account manager.\"\nself_service: false\ntoken_lifetime: \"Tokens are short-lived (typically minutes to an hour).\"\nrefresh_guidance: \"refresh when the remaining lifetime drops below 25% of expires_in\"\nunauthenticated_operations:\n- GET /status\n"
source_yaml_url: https://artifacts.apis.io/aura-vision/authentication/aura-vision-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Retail Analytics
- Computer Vision
- Artificial Intelligence
- Footfall Counting
- In-Store Analytics
- Video Analytics
---
