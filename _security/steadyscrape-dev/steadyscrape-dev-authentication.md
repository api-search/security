---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SteadyScrape Ads Intel Authentication
name_suffix: Authentication
oauth_flows: []
overview: SteadyScrape Ads Intel declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SteadyScrape Ads Intel
provider_slug: steadyscrape-dev
scheme_count: 1
schemes:
- authorization_server: https://console-backend.apify.com
  bearer_methods:
  - header
  description: You sign in with your own Apify account (free to create). Apify runs the sign-in (OAuth 2.1 with PKCE); we never see your Apify password.
  discovery: https://mcp.steadyscrape.dev/.well-known/oauth-protected-resource/ads/mcp
  dynamic_client_registration: documented (Apify shows a note that the app was registered dynamically)
  flow: authorization_code
  name: apify-oauth
  pkce: true
  scopes:
  - full_api_access
  type: oauth2
slug: steadyscrape-dev-authentication
source_filename: steadyscrape-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://mcp.steadyscrape.dev/ads\ndocs: https://mcp.steadyscrape.dev/ads\nschemes:\n- name: apify-oauth\n  type: oauth2\n  flow: authorization_code\n  pkce: true\n  description: You sign in with your own Apify account (free to create). Apify runs the sign-in (OAuth 2.1 with\n    PKCE); we never see your Apify password.\n  authorization_server: https://console-backend.apify.com\n  scopes:\n  - full_api_access\n  bearer_methods:\n  - header\n  discovery: https://mcp.steadyscrape.dev/.well-known/oauth-protected-resource/ads/mcp\n  dynamic_client_registration: documented (Apify shows a note that the app was registered dynamically)\nnon_interactive: false\nnote: Every tool call runs in the caller's Apify account; tokens pass through the Cloudflare Worker and are not\n  stored (privacy policy).\n"
source_yaml_url: https://artifacts.apis.io/steadyscrape-dev/authentication/steadyscrape-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Advertising
- Ad Intelligence
- Competitive Intelligence
- MCP
- Google Ads
- TikTok
- Marketing
---
