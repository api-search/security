---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Everlange Authentication
name_suffix: Authentication
oauth_flows: []
overview: Everlange declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Everlange
provider_slug: aeotool-io
scheme_count: 2
schemes:
- applies_to: https://everlange.com/api/mcp
  authorizationUrl: https://everlange.com/api/mcp-oauth/authorize
  bearer_methods:
  - header
  dynamic_client_registration: true
  flow: authorizationCode
  name: mcp-oauth
  pkce: S256
  registrationUrl: https://everlange.com/api/mcp-oauth/register
  scopes:
  - mcp
  tokenUrl: https://everlange.com/api/mcp-oauth/token
  type: oauth2
- applies_to: https://everlange.com/api/mcp
  evidence: 'Auth : ajoute ?key=wl_… à l’URL du connecteur.'
  in: query
  name: white-label-key
  param: key
  prefix: wl_
  type: apiKey
slug: aeotool-io-authentication
source_filename: aeotool-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://everlange.com/.well-known/oauth-protected-resource\n- https://everlange.com/.well-known/oauth-authorization-server\n- https://everlange.com/api/mcp (initialize instructions)\ndocs: https://everlange.com/mcp-agences\nschemes:\n- name: mcp-oauth\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  dynamic_client_registration: true\n  authorizationUrl: https://everlange.com/api/mcp-oauth/authorize\n  tokenUrl: https://everlange.com/api/mcp-oauth/token\n  registrationUrl: https://everlange.com/api/mcp-oauth/register\n  scopes:\n  - mcp\n  bearer_methods:\n  - header\n  applies_to: https://everlange.com/api/mcp\n- name: white-label-key\n  type: apiKey\n  in: query\n  param: key\n  prefix: wl_\n  applies_to: https://everlange.com/api/mcp\n  evidence: 'Auth : ajoute ?key=wl_… à l’URL du connecteur.'\nsummary: The MCP server is an OAuth 2.1 protected resource (RFC 9728 metadata, PKCE S256, dynamic registration, public\
  \ clients);\n  agencies may instead append a wl_ white-label key to the connector URL. Google Ads tools additionally depend on the user\n  having connected Google Ads via OAuth (adwords scope) in the app.\n"
source_yaml_url: https://artifacts.apis.io/aeotool-io/authentication/aeotool-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Answer Engine Optimization
- Geo
- AI Search Optimization
- SEO
- MCP
- Google Ads
- WordPress
- Marketing
---
