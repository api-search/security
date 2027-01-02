---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: EasyReserv Authentication
name_suffix: Authentication
oauth_flows: []
overview: EasyReserv declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: EasyReserv
provider_slug: easyreserv-io
scheme_count: 3
schemes:
- access_token_lifetime_seconds: 3600
  bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://api.easyreserv.io/oauth/authorize
      refreshUrl: https://api.easyreserv.io/oauth/token
      scopes:
        b2c:book: Book, list and cancel reservations in the name of the signed-in EasyReserv user through the B2C MCP (https://api.easyreserv.io/b2c/mcp)
        mcp:read: Read-only access to EasyOS business data through the ERP MCP (https://api.easyreserv.io/mcp)
      tokenUrl: https://api.easyreserv.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce:
  - S256
  registration_endpoint: https://api.easyreserv.io/oauth/register
  resource_indicators_supported: true
  revocation_endpoint: https://api.easyreserv.io/oauth/revoke
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
- name: easyos-connector-key
  note: The EasyOS AI connector page lets a business "Connect your assistant from the browser or generate a key" (https://business.easyreserv.io/en/ai-assistant). Header name and format are not published.
  type: apiKey
- name: anonymous
  note: 'search_places, get_place_details, check_availability, book_as_guest and get_booking_link on https://api.easyreserv.io/b2c/mcp need no account (https://easyreserv.io/.well-known/mcp.json: authentication.required false).'
  type: none
slug: easyreserv-io-authentication
source_filename: easyreserv-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://api.easyreserv.io/.well-known/oauth-authorization-server; https://api.easyreserv.io/.well-known/oauth-protected-resource; https://api.easyreserv.io/.well-known/oauth-protected-resource/b2c/mcp; https://easyreserv.io/.well-known/mcp.json\ndocs: https://easyreserv.io/llms.txt\nsummary: OAuth 2.0 authorization code with PKCE (S256) and refresh tokens, issued by https://api.easyreserv.io, protecting two MCP resources. Public clients are allowed (token_endpoint_auth_methods none), dynamic client registration is offered, and resource indicators are supported. The B2C booking MCP works anonymously for search, availability and guest booking; account-bound tools need b2c:book. The ERP MCP needs mcp:read; EasyOS also lets a business generate a key for it.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.easyreserv.io/oauth/authorize\n      tokenUrl: https://api.easyreserv.io/oauth/token\n\
  \      refreshUrl: https://api.easyreserv.io/oauth/token\n      scopes:\n        mcp:read: Read-only access to EasyOS business data through the ERP MCP (https://api.easyreserv.io/mcp)\n        b2c:book: Book, list and cancel reservations in the name of the signed-in EasyReserv user through the B2C MCP (https://api.easyreserv.io/b2c/mcp)\n  pkce:\n  - S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  registration_endpoint: https://api.easyreserv.io/oauth/register\n  revocation_endpoint: https://api.easyreserv.io/oauth/revoke\n  resource_indicators_supported: true\n  access_token_lifetime_seconds: 3600\n  bearer_methods:\n  - header\n- name: easyos-connector-key\n  type: apiKey\n  note: The EasyOS AI connector page lets a business \"Connect your assistant from the browser or generate a key\" (https://business.easyreserv.io/en/ai-assistant). Header name and format are not published.\n\
  - name: anonymous\n  type: none\n  note: 'search_places, get_place_details, check_availability, book_as_guest and get_booking_link on https://api.easyreserv.io/b2c/mcp need no account (https://easyreserv.io/.well-known/mcp.json: authentication.required false).'\n"
source_yaml_url: https://artifacts.apis.io/easyreserv-io/authentication/easyreserv-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Reservations
- Booking
- Restaurant
- Hospitality
- MCP
- ERP
- Point-of-Sale
- Moldova
---
