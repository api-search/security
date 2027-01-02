---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TripDeDee Authentication
name_suffix: Authentication
oauth_flows: []
overview: TripDeDee declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: TripDeDee
provider_slug: tripdedee-com
scheme_count: 2
schemes:
- applies_to: 'https://tripdedee.com/api/ai/mcp (anonymous MCP: search, menus, delivery quotes, order links)'
  evidence: initialize and tools/list returned HTTP 200 with no credentials (probed 2026-12-24); the setup guide says the no-login endpoint is for searching shops, viewing prices and requesting order links.
  name: none
  type: none
- applies_to: https://tripdedee.com/api/ai/mcp/me (MCP) and the place_order / hire_person skills of the A2A agent at https://tripdedee.com/api/ai/a2a
  authorization_url: https://tripdedee.com/api/ai/oauth/authorize
  bearer_methods:
  - header
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  identity_provider: LINE (sign in with LINE)
  issuer: https://tripdedee.com/api/ai
  name: tripdedee
  pkce: S256
  registration_url: https://tripdedee.com/api/ai/oauth/register
  revocation_url: https://tripdedee.com/api/ai/oauth/revoke
  scopes:
  - read
  - order
  - books
  token_endpoint_auth_methods:
  - none
  token_lifetime: Access tokens given to AI apps are stored only as one-way hashes, expire after 1 hour, and work only for this connector.
  token_lifetime_source: https://tripdedee.com/ai/privacy
  token_url: https://tripdedee.com/api/ai/oauth/token
  type: oauth2
slug: tripdedee-com-authentication
source_filename: tripdedee-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://tripdedee.com/api/ai/.well-known/oauth-authorization-server\n- https://tripdedee.com/api/ai/.well-known/oauth-protected-resource\n- https://tripdedee.com/.well-known/agent-card.json\n- https://tripdedee.com/ai\n- https://tripdedee.com/ai/privacy\ndocs: https://tripdedee.com/ai\nschemes:\n- name: none\n  type: none\n  applies_to: 'https://tripdedee.com/api/ai/mcp (anonymous MCP: search, menus, delivery quotes, order links)'\n  evidence: initialize and tools/list returned HTTP 200 with no credentials (probed 2026-12-24); the setup guide says the no-login endpoint is\n    for searching shops, viewing prices and requesting order links.\n- name: tripdedee\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_url: https://tripdedee.com/api/ai/oauth/authorize\n  token_url: https://tripdedee.com/api/ai/oauth/token\n  registration_url: https://tripdedee.com/api/ai/oauth/register\n  revocation_url: https://tripdedee.com/api/ai/oauth/revoke\n\
  \  issuer: https://tripdedee.com/api/ai\n  token_endpoint_auth_methods:\n  - none\n  grant_types:\n  - authorization_code\n  - refresh_token\n  scopes:\n  - read\n  - order\n  - books\n  identity_provider: LINE (sign in with LINE)\n  bearer_methods:\n  - header\n  applies_to: https://tripdedee.com/api/ai/mcp/me (MCP) and the place_order / hire_person skills of the A2A agent at https://tripdedee.com/api/ai/a2a\n  token_lifetime: Access tokens given to AI apps are stored only as one-way hashes, expire after 1 hour, and work only for this connector.\n  token_lifetime_source: https://tripdedee.com/ai/privacy\nsummary:\n  style: OAuth 2.1 authorization code + PKCE with dynamic client registration (public clients), LINE as the identity provider; anonymous access\n    for read-only discovery.\n  api_keys: none documented\n"
source_yaml_url: https://artifacts.apis.io/tripdedee-com/authentication/tripdedee-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Food Delivery
- Thailand
- Local Commerce
- MCP
- A2A
- Hotels
- Marketplace
- AI Agents
---
