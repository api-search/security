---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Roame Authentication
name_suffix: Authentication
oauth_flows: []
overview: Roame declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Roame
provider_slug: roame
scheme_count: 3
schemes:
- applies_to: Roame MCP server, search_award_fares only
  name: guest
  note: '"Without signing in, your app can search cached fares as a guest." Guest allowance is shared per IP address.'
  type: none
- applies_to: Roame MCP server (https://routes.roame.travel/mcp)
  authorization_server: https://clerk.roame.travel
  bearer_methods:
  - header
  dynamic_client_registration: https://clerk.roame.travel/oauth/register
  flows:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  name: roame-oauth
  note: 'Clients leave API key and client secret fields empty: "To use your Roame account, choose OAuth if your app asks. Your app discovers the sign-in page."'
  pkce: S256
  scopes:
  - docs:read
  - usage:read
  - search:cached
  - search:live
  - alerts:read
  - alerts:write
  - offline_access
  type: oauth2
- applies_to: Roame Developers award fare search API
  name: developer-api-key
  note: The developer portal advertises "One API key, generated SDKs, usage-based billing"; key format and header are documented only behind the portal sign-in ("New to Roame Developers? Email api@roame.travel and we will set up your organization.").
  type: apiKey
slug: roame-authentication
source_filename: roame-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://roame.travel/mcp\n- https://routes.roame.travel/.well-known/oauth-protected-resource\n- https://clerk.roame.travel/.well-known/oauth-authorization-server\n- https://developers.roame.travel/\ndocs: https://roame.travel/mcp\nschemes:\n- name: guest\n  type: none\n  applies_to: Roame MCP server, search_award_fares only\n  note: '\"Without signing in, your app can search cached fares as a guest.\" Guest allowance is shared per IP address.'\n- name: roame-oauth\n  type: oauth2\n  applies_to: Roame MCP server (https://routes.roame.travel/mcp)\n  authorization_server: https://clerk.roame.travel\n  flows:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  pkce: S256\n  dynamic_client_registration: https://clerk.roame.travel/oauth/register\n  bearer_methods: [header]\n  scopes: [docs:read, usage:read, search:cached, search:live, alerts:read, alerts:write, offline_access]\n  note:\
  \ 'Clients leave API key and client secret fields empty: \"To use your Roame account, choose OAuth if your app asks. Your app discovers the sign-in page.\"'\n- name: developer-api-key\n  type: apiKey\n  applies_to: Roame Developers award fare search API\n  note: 'The developer portal advertises \"One API key, generated SDKs, usage-based billing\"; key format and header are documented only behind the portal sign-in (\"New to Roame Developers? Email api@roame.travel and we will set up your organization.\").'\n"
source_yaml_url: https://artifacts.apis.io/roame/authentication/roame-authentication.yml
summary_line: 3 schemes
tags:
- Flights
- Hotels
- Points
- Miles
- Travel Search
- Membership
- Award Travel
---
