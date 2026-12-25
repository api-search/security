---
anonymous_access: false
api_key_in: []
api_specs:
- filename: buzzlytics-io-openapi-generated.yml
  format: yaml
  label: Buzzlytics API
  slug: buzzlytics-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buzzlytics-io/openapi/_ae-authored/buzzlytics-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Buzzlytics Authentication
name_suffix: Authentication
oauth_flows: []
overview: Buzzlytics declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Buzzlytics
provider_slug: buzzlytics-io
scheme_count: 3
schemes:
- applies_to: REST API https://api.buzzlytics.io/v2
  detail: Get a key in Settings, API. Generating a new key replaces the old one, and the old one stops working right away. Delete the key to turn API access off.
  header: X-API-KEY
  in: header
  key_format: Keys look like a UUID.
  key_management: The signed-in app manages keys through GET, POST and DELETE /v1/api-key. Those calls use your app session, not an API key, so most people just use Settings.
  name: apiKey
  plan_restriction: Keys work on every plan except Creator, and not on seats limited to specific projects.
  team_behavior: A team member's key reads the workspace owner's data and spends the workspace's unlocks.
  type: apiKey
- applies_to: MCP server https://api.buzzlytics.io/mcp (Streamable HTTP)
  detail: 'Claude, ChatGPT and other apps sign in with OAuth: add the URL as a custom connector, sign in to Buzzlytics and approve. Revoke it any time in Settings, Integrations, Connected apps.'
  name: mcpOAuth
  scopes_documented: false
  type: oauth2
- applies_to: MCP server https://api.buzzlytics.io/mcp
  detail: 'Scripts, CI and editors can send an API key instead, as Authorization: Bearer your-key or X-API-KEY.'
  name: mcpBearer
  scheme: bearer
  type: http
slug: buzzlytics-io-authentication
source_filename: buzzlytics-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.buzzlytics.io/developers\ndocs: https://www.buzzlytics.io/developers\nsummary: Every /v2 REST call sends an API key in the X-API-KEY header over HTTPS. The hosted MCP connector accepts OAuth (custom-connector sign-in) or the same API key as a Bearer token or X-API-KEY.\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: X-API-KEY\n  applies_to: REST API https://api.buzzlytics.io/v2\n  key_format: \"Keys look like a UUID.\"\n  detail: \"Get a key in Settings, API. Generating a new key replaces the old one, and the old one stops working right away. Delete the key to turn API access off.\"\n  plan_restriction: \"Keys work on every plan except Creator, and not on seats limited to specific projects.\"\n  team_behavior: \"A team member's key reads the workspace owner's data and spends the workspace's unlocks.\"\n  key_management: \"The signed-in app manages keys through GET, POST and DELETE /v1/api-key.\
  \ Those calls use your app session, not an API key, so most people just use Settings.\"\n- name: mcpOAuth\n  type: oauth2\n  applies_to: MCP server https://api.buzzlytics.io/mcp (Streamable HTTP)\n  detail: \"Claude, ChatGPT and other apps sign in with OAuth: add the URL as a custom connector, sign in to Buzzlytics and approve. Revoke it any time in Settings, Integrations, Connected apps.\"\n  scopes_documented: false\n- name: mcpBearer\n  type: http\n  scheme: bearer\n  applies_to: MCP server https://api.buzzlytics.io/mcp\n  detail: \"Scripts, CI and editors can send an API key instead, as Authorization: Bearer your-key or X-API-KEY.\"\n"
source_yaml_url: https://artifacts.apis.io/buzzlytics-io/authentication/buzzlytics-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Analytics
- Social Media
- TikTok
- Influencer Marketing
- Creator Analytics
- Short-Form Video
- MCP
---
