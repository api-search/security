---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: 7be-io-oauth-api-openapi.yml
  format: yaml
  label: 7BE OAuth API
  slug: 7be-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/7be-io/openapi/7be-io-oauth-api-openapi.yml
- filename: 7be-io-sellers-api-openapi.yml
  format: yaml
  label: 7BE Sellers API
  slug: 7be-io-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/7be-io/openapi/7be-io-sellers-api-openapi.yml
- filename: 7be-io-shipstation-api-openapi.yml
  format: yaml
  label: 7BE Shipstation API
  slug: 7be-io-shipstation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/7be-io/openapi/7be-io-shipstation-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: derived
name: 7BE Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: 7BE secures its APIs with apiKey, http, and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: 7BE
provider_slug: 7be-io
scheme_count: 4
schemes:
- description: The door's own key (door_…), a tool's key to the door (from OAuth or the connect page), or the seller's signed-in session.
  name: door
  scheme: bearer
  sources:
  - openapi/7be-io-0cean-seller-channel-api-openapi.yml
  type: http
- description: 'The tool''s own key (int_…): its calls are counted as the tool''s, with room for many sellers.'
  in: header
  name: tool
  parameter: X-Integrator-Key
  sources:
  - openapi/7be-io-0cean-seller-channel-api-openapi.yml
  type: apiKey
- flows:
  - authorizationUrl: https://get0cean.com/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://get0cean.com/oauth/token
  name: oauth
  sources:
  - openapi/7be-io-0cean-seller-channel-api-openapi.yml
  type: oauth2
- description: 'ShipStation''s Custom Store: the door''s short name and its key.'
  name: shipstation
  scheme: basic
  sources:
  - openapi/7be-io-0cean-seller-channel-api-openapi.yml
  type: http
slug: 7be-io-authentication
source_filename: 7be-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/7be-io-0cean-seller-channel-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: door\n  type: http\n  scheme: bearer\n  description: The door's own key (door_…), a tool's key to the door (from OAuth or the connect\n    page), or the seller's signed-in session.\n  sources:\n  - openapi/7be-io-0cean-seller-channel-api-openapi.yml\n- name: tool\n  type: apiKey\n  in: header\n  parameter: X-Integrator-Key\n  description: 'The tool''s own key (int_…): its calls are counted as the tool''s, with room\n    for many sellers.'\n  sources:\n  - openapi/7be-io-0cean-seller-channel-api-openapi.yml\n- name: oauth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://get0cean.com/oauth/authorize\n    tokenUrl: https://get0cean.com/oauth/token\n    scopes: 1\n  sources:\n  - openapi/7be-io-0cean-seller-channel-api-openapi.yml\n\
  - name: shipstation\n  type: http\n  scheme: basic\n  description: 'ShipStation''s Custom Store: the door''s short name and its key.'\n  sources:\n  - openapi/7be-io-0cean-seller-channel-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/7be-io/authentication/7be-io-authentication.yml
summary_line: apiKey/http/oauth2 · 4 schemes
tags:
- Company
- Commerce
- Shopping
- E-Commerce
- AI Agents
- MCP
- Marketplace
- Sellers
- Webhook
---
