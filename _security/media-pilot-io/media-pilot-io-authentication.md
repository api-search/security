---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MediaPilot Authentication
name_suffix: Authentication
oauth_flows: []
overview: MediaPilot declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MediaPilot
provider_slug: media-pilot-io
scheme_count: 1
schemes:
- applies_to: https://mcp.media-pilot.io/mcp and https://mcp.media-pilot.io/claude
  authorization_url: https://www.media-pilot.io/oauth/authorize
  bearer_methods:
  - header
  dynamic_client_registration: true
  flows:
  - authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  note: 'Docs: "Sign-in OAuth 2.1, PKCE, dynamic client registration" and "No API key to copy." Access tokens last one hour; refresh tokens are rotated on every use and expire after 30 days without use.'
  pkce: S256
  registration_url: https://www.media-pilot.io/oauth/register
  scopes:
  - read
  - draft
  - schedule
  - publish
  token_endpoint_auth_methods:
  - client_secret_post
  - none
  token_url: https://www.media-pilot.io/oauth/token
  type: oauth2
slug: media-pilot-io-authentication
source_filename: media-pilot-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.media-pilot.io/docs/mcp\n- https://mcp.media-pilot.io/.well-known/oauth-authorization-server\ndocs: https://www.media-pilot.io/docs/mcp\nname: MediaPilot authentication\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  dynamic_client_registration: true\n  authorization_url: https://www.media-pilot.io/oauth/authorize\n  token_url: https://www.media-pilot.io/oauth/token\n  registration_url: https://www.media-pilot.io/oauth/register\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - client_secret_post\n  - none\n  bearer_methods:\n  - header\n  scopes:\n  - read\n  - draft\n  - schedule\n  - publish\n  applies_to: https://mcp.media-pilot.io/mcp and https://mcp.media-pilot.io/claude\n  note: 'Docs: \"Sign-in OAuth 2.1, PKCE, dynamic client registration\" and \"No API key to copy.\" Access tokens last\n    one hour; refresh tokens\
  \ are rotated on every use and expire after 30 days without use.'\napi_keys: false\n"
source_yaml_url: https://artifacts.apis.io/media-pilot-io/authentication/media-pilot-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- LinkedIn
- Social Media
- Content Marketing
- Artificial Intelligence
- MCP
- Scheduling
---
