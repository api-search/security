---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ampee Authentication
name_suffix: Authentication
oauth_flows: []
overview: ampee declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ampee
provider_slug: ampee-io
scheme_count: 2
schemes:
- applies_to: https://api.ampee.io/mcp
  bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://api.ampee.io/oauth/authorize
      refreshUrl: https://api.ampee.io/oauth/token
      scopes:
        control: Pause, boost or change charging
        read: Read charging status, history, savings and solar forecast
      tokenUrl: https://api.ampee.io/oauth/token
  name: ampee OAuth (MCP server)
  note: Read from the authorization-server metadata the provider serves; the MCP page says users sign in with the email address they use for ampee and choose read-only or read-and-control access.
  pkce: S256
  registration_endpoint: https://api.ampee.io/oauth/register
  revocation_endpoint: https://api.ampee.io/oauth/revoke
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  - private_key_jwt
  type: oauth2
- applies_to: https://api.ampee.io/push/solar-data
  in: body
  name: Push key
  note: Generated in the ampee app under Bring your own meter ("Generate my push key") and sent in the JSON body; the docs say it "authorizes readings for your account" and can be rotated in the same place.
  parameter: apiKey
  type: apiKey
slug: ampee-io-authentication
source_filename: ampee-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://api.ampee.io/.well-known/oauth-authorization-server\n- https://api.ampee.io/.well-known/oauth-protected-resource\n- https://ampee.io/mcp/\n- https://api.ampee.io/guides/send-solar-data-to-ampee-push-api\ndocs: https://ampee.io/mcp/\nschemes:\n- name: ampee OAuth (MCP server)\n  type: oauth2\n  applies_to: https://api.ampee.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.ampee.io/oauth/authorize\n      tokenUrl: https://api.ampee.io/oauth/token\n      refreshUrl: https://api.ampee.io/oauth/token\n      scopes:\n        read: Read charging status, history, savings and solar forecast\n        control: Pause, boost or change charging\n  pkce: S256\n  registration_endpoint: https://api.ampee.io/oauth/register\n  revocation_endpoint: https://api.ampee.io/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  - private_key_jwt\n  bearer_methods:\n\
  \  - header\n  note: Read from the authorization-server metadata the provider serves; the MCP page says users sign in with the email address they use for ampee and choose read-only or read-and-control access.\n- name: Push key\n  type: apiKey\n  in: body\n  parameter: apiKey\n  applies_to: https://api.ampee.io/push/solar-data\n  note: 'Generated in the ampee app under Bring your own meter (\"Generate my push key\") and sent in the JSON body; the docs say it \"authorizes readings for your account\" and can be rotated in the same place.'\nsummary:\n  mcp: OAuth 2.0 authorization code with PKCE and dynamic client registration\n  push: per-account push key in the request body\n"
source_yaml_url: https://artifacts.apis.io/ampee-io/authentication/ampee-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Electric Vehicles
- EV Charging
- Solar
- Energy
- MCP
- Smart Home
---
