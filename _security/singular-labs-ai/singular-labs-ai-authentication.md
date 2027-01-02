---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Singular Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Singular Labs declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Singular Labs
provider_slug: singular-labs-ai
scheme_count: 2
schemes:
- applies_to:
  - https://house.singular-labs.ai/mcp/house
  - https://signal.singular-labs.ai/mcp
  authorization_endpoint: https://auth.singular-labs.ai/login/oauth/authorize
  bearer_methods:
  - header
  device_authorization_endpoint: https://auth.singular-labs.ai/api/device-auth
  issuer: https://auth.singular-labs.ai
  name: oauth2
  pkce:
  - S256
  registration_endpoint: https://auth.singular-labs.ai/api/oauth/register
  scopes_supported:
  - openid
  - email
  - profile
  - address
  - phone
  - offline_access
  token_endpoint: https://auth.singular-labs.ai/api/login/oauth/access_token
  type: oauth2
- applies_to:
  - https://house.singular-labs.ai/mcp/house
  description: 'RFC 8628 device authorization grant fronted by the House MCP host: POST /mcp/connect then poll /mcp/connect/token; the person approves in their own browser.'
  name: device-link-sign-in
  start: https://house.singular-labs.ai/mcp/connect
  token: https://house.singular-labs.ai/mcp/connect/token
  type: oauth2-device-code
slug: singular-labs-ai-authentication
source_filename: singular-labs-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://auth.singular-labs.ai/.well-known/oauth-authorization-server\n- https://house.singular-labs.ai/.well-known/oauth-protected-resource/mcp/house\n- https://signal.singular-labs.ai/.well-known/oauth-protected-resource/mcp\n- https://house.singular-labs.ai/llms.txt\ndocs: https://house.singular-labs.ai/ai\nschemes:\n- name: oauth2\n  type: oauth2\n  issuer: https://auth.singular-labs.ai\n  authorization_endpoint: https://auth.singular-labs.ai/login/oauth/authorize\n  token_endpoint: https://auth.singular-labs.ai/api/login/oauth/access_token\n  registration_endpoint: https://auth.singular-labs.ai/api/oauth/register\n  device_authorization_endpoint: https://auth.singular-labs.ai/api/device-auth\n  pkce:\n  - S256\n  scopes_supported:\n  - openid\n  - email\n  - profile\n  - address\n  - phone\n  - offline_access\n  bearer_methods:\n  - header\n  applies_to:\n  - https://house.singular-labs.ai/mcp/house\n  - https://signal.singular-labs.ai/mcp\n\
  - name: device-link-sign-in\n  type: oauth2-device-code\n  description: 'RFC 8628 device authorization grant fronted by the House MCP host: POST /mcp/connect then poll /mcp/connect/token; the person approves in their own browser.'\n  start: https://house.singular-labs.ai/mcp/connect\n  token: https://house.singular-labs.ai/mcp/connect/token\n  applies_to:\n  - https://house.singular-labs.ai/mcp/house\nnote: Authorization server metadata is served by a Casdoor instance (custom urn:casdoor grant types listed). Endpoints were read from metadata and docs, never called.\n"
source_yaml_url: https://artifacts.apis.io/singular-labs-ai/authentication/singular-labs-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- AI Agents
- 3D Modeling
- Home Design
- Trading
- Backtesting
- OAuth
- Israel
---
