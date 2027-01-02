---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: 3Bids Authentication
name_suffix: Authentication
oauth_flows: []
overview: 3Bids declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: 3Bids
provider_slug: 3bids-io
scheme_count: 2
schemes:
- applies_to: https://mcp.3bids.io/mcp
  bearer_methods:
  - header
  challenge: 'HTTP 401 {"error":"invalid_token"} with WWW-Authenticate: Bearer resource_metadata="https://mcp.3bids.io/.well-known/oauth-protected-resource"'
  dynamic_client_registration: https://clerk.3bids.io/oauth/register
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  issuer: https://clerk.3bids.io
  name: 3Bids MCP OAuth
  note: registration_endpoint is advertised by the OpenID configuration document (the RFC 8414 document omits it).
  openid_connect: https://clerk.3bids.io/.well-known/openid-configuration
  pkce:
  - S256
  provider: Clerk (clerk.3bids.io)
  token_endpoint_auth_methods:
  - client_secret_basic
  - none
  - client_secret_post
  type: oauth2
- applies_to: '@3bids/mcp-contractor --bundle affiliate'
  name: Affiliate MCP token
  note: Generated from Share & Earn -> Claude MCP in the affiliate dashboard; read-only, expires after 1 year, revocable; validates only against the affiliate bundle.
  source: https://www.npmjs.com/package/@3bids/mcp-contractor
  type: bearer
slug: 3bids-io-authentication
source_filename: 3bids-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.3bids.io/.well-known/oauth-protected-resource\n- https://clerk.3bids.io/.well-known/oauth-authorization-server\n- https://clerk.3bids.io/.well-known/openid-configuration\nname: 3Bids authentication\nschemes:\n- name: 3Bids MCP OAuth\n  type: oauth2\n  applies_to: https://mcp.3bids.io/mcp\n  provider: Clerk (clerk.3bids.io)\n  issuer: https://clerk.3bids.io\n  bearer_methods: [header]\n  grant_types: [authorization_code, refresh_token, 'urn:ietf:params:oauth:grant-type:device_code']\n  pkce: [S256]\n  token_endpoint_auth_methods: [client_secret_basic, none, client_secret_post]\n  dynamic_client_registration: https://clerk.3bids.io/oauth/register\n  openid_connect: https://clerk.3bids.io/.well-known/openid-configuration\n  challenge: 'HTTP 401 {\"error\":\"invalid_token\"} with WWW-Authenticate: Bearer resource_metadata=\"https://mcp.3bids.io/.well-known/oauth-protected-resource\"'\n  note: registration_endpoint\
  \ is advertised by the OpenID configuration document (the RFC 8414 document omits it).\n- name: Affiliate MCP token\n  type: bearer\n  applies_to: '@3bids/mcp-contractor --bundle affiliate'\n  source: https://www.npmjs.com/package/@3bids/mcp-contractor\n  note: Generated from Share & Earn -> Claude MCP in the affiliate dashboard; read-only, expires after 1 year,\n    revocable; validates only against the affiliate bundle.\n"
source_yaml_url: https://artifacts.apis.io/3bids-io/authentication/3bids-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Contractors
- Home Services
- Field Service Management
- CRM
- Dispatch
- MCP
---
