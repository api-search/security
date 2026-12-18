---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: EveryApp Authentication
name_suffix: Authentication
oauth_flows: []
overview: EveryApp declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: EveryApp
provider_slug: everyapp
scheme_count: 5
schemes:
- applies_to: https://<gateway>/mcp
  client_registration:
  - Client ID Metadata Document (CIMD)
  - dynamic client registration (/oauth/register, MCP_DCR_ENABLED)
  discovery:
  - /.well-known/oauth-protected-resource/mcp
  - /.well-known/oauth-authorization-server
  flows:
  - authorizationCode
  name: oauth2
  pkce: S256 required
  text: The Gateway is its own authorization server. Clients identify with a Client ID Metadata Document (CIMD) or register (`/oauth/register`). PKCE S256 is required.
  type: oauth2
- applies_to: https://<gateway>/mcp and private app routes
  header: 'Authorization: Bearer epat_…'
  name: personal-access-token
  scheme: bearer
  text: 'A personal access token `Authorization: Bearer epat_…`'
  token_prefix: epat_
  type: http
- applies_to: browser access to apps through the Gateway
  in: cookie
  name: session-cookie
  text: 'Authenticates the session cookie or a personal access token (`Authorization: Bearer epat_…`). Behind Cloudflare Access it also checks Access''s signed header.'
  type: apiKey
- applies_to: Gateway -> app Worker (verified by everyApp() from @every-app/sdk)
  header: x-everyapp-identity
  name: identity-token
  scheme: bearer-jwt
  text: pinned `alg` and `kid`, the keys in `EVERYAPP_IDENTITY_PUBLIC_KEYS` (current and next, for rotation), audience, issuer and expiry. A failure is `401 unauthenticated`.
  type: http
- algorithm: HMAC-SHA256 over <t>.<raw body>
  applies_to: outbound webhook deliveries
  header: x-everyapp-signature
  name: webhook-signature
  tolerance: 300 seconds
  type: hmac
slug: everyapp-authentication
source_filename: everyapp-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://everyapp.com/docs/agent/mcp\ndocs: https://everyapp.com/docs/agent/mcp\nnote: 'Self-hosted: every Gateway (https://<gateway>) is its own authorization server; there is no shared EveryApp API host.'\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorizationCode\n  pkce: S256 required\n  client_registration:\n  - Client ID Metadata Document (CIMD)\n  - dynamic client registration (/oauth/register, MCP_DCR_ENABLED)\n  discovery:\n  - /.well-known/oauth-protected-resource/mcp\n  - /.well-known/oauth-authorization-server\n  applies_to: https://<gateway>/mcp\n  text: The Gateway is its own authorization server. Clients identify with a Client ID Metadata Document (CIMD) or register (`/oauth/register`). PKCE S256 is required.\n- name: personal-access-token\n  type: http\n  scheme: bearer\n  token_prefix: epat_\n  header: 'Authorization: Bearer epat_…'\n  applies_to: https://<gateway>/mcp and private app routes\n\
  \  text: 'A personal access token `Authorization: Bearer epat_…`'\n- name: session-cookie\n  type: apiKey\n  in: cookie\n  applies_to: browser access to apps through the Gateway\n  text: 'Authenticates the session cookie or a personal access token (`Authorization: Bearer epat_…`). Behind Cloudflare Access it also checks Access''s signed header.'\n- name: identity-token\n  type: http\n  scheme: bearer-jwt\n  header: x-everyapp-identity\n  applies_to: Gateway -> app Worker (verified by everyApp() from @every-app/sdk)\n  text: pinned `alg` and `kid`, the keys in `EVERYAPP_IDENTITY_PUBLIC_KEYS` (current and next, for rotation), audience, issuer and expiry. A failure is `401 unauthenticated`.\n- name: webhook-signature\n  type: hmac\n  header: x-everyapp-signature\n  algorithm: HMAC-SHA256 over <t>.<raw body>\n  tolerance: 300 seconds\n  applies_to: outbound webhook deliveries\ndocs_pages:\n- https://everyapp.com/docs/agent/identity\n- https://everyapp.com/docs/agent/events\n- https://everyapp.com/docs/agent/cli\n"
source_yaml_url: https://artifacts.apis.io/everyapp/authentication/everyapp-authentication.yml
summary_line: 5 schemes
tags:
- Company
- Open Source
- Self Hosting
- Cloudflare
- AI Agents
- Business Software
- Developer Tools
---
