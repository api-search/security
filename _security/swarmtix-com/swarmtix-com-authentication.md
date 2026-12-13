---
anonymous_access: false
api_key_in: []
auth_types: []
description: Swarmtix MCP uses OAuth 2.1 with the authorization code flow and PKCE. Clients obtain a bearer token that is sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Swarmtix Authentication
name_suffix: Authentication
oauth_flows: []
overview: Swarmtix declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Swarmtix
provider_slug: swarmtix-com
scheme_count: 1
schemes:
- authorize_url: https://swarmtix.com/connect/authorize
  evidence: Authentication OAuth 2.1, authorization code with PKCE
  flows:
  - authorization_code
  how_to_obtain: Run the authorization code flow with PKCE (S256 required) by opening the /connect/authorize endpoint in a browser, signing in, approving the consent screen, and exchanging the returned code at /connect/token to receive an access token.
  name: OAuth 2.1, authorization code with PKCE
  scopes:
  - profile
  - events:read
  - events:write
  - events:publish
  - orders:read
  - attendees:read
  - analytics:read
  - discounts:read
  - discounts:write
  - organization:read
  type: oauth2
slug: swarmtix-com-authentication
source_filename: swarmtix-com-authentication.yml
source_heading: Authentication Profile
source_url: https://swarmtix.com/docs/mcp/authentication
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://swarmtix.com/docs/mcp/authentication\nsources:\n- https://swarmtix.com/docs/mcp/authentication\n- https://swarmtix.com/docs/guides/getting-started\n- https://swarmtix.com/docs/guides/payment-setup\n- https://swarmtix.com/docs/mcp/connecting\ndescription: Swarmtix MCP uses OAuth 2.1 with the authorization code flow and PKCE. Clients obtain a bearer token that is sent in the Authorization\n  header.\nschemes:\n- type: oauth2\n  name: OAuth 2.1, authorization code with PKCE\n  evidence: Authentication OAuth 2.1, authorization code with PKCE\n  flows:\n  - authorization_code\n  authorize_url: https://swarmtix.com/connect/authorize\n  scopes:\n  - profile\n  - events:read\n  - events:write\n  - events:publish\n  - orders:read\n  - attendees:read\n  - analytics:read\n  - discounts:read\n  - discounts:write\n  - organization:read\n  how_to_obtain: Run the authorization code flow\
  \ with PKCE (S256 required) by opening the /connect/authorize endpoint in a browser, signing in,\n    approving the consent screen, and exchanging the returned code at /connect/token to receive an access token.\nnote: There is no API key or static token; authentication is performed via the OAuth bearer token sent in the Authorization header.\ndocs: https://swarmtix.com/docs/mcp/authentication\n"
source_yaml_url: https://artifacts.apis.io/swarmtix-com/authentication/swarmtix-com-authentication.yml
summary_line: 1 scheme
tags:
- Event Ticketing
- Software-as-a-Service
- Payments
- White Label
- Integration
- Company
---
