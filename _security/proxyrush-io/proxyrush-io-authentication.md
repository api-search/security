---
anonymous_access: false
api_key_in: []
auth_types: []
description: 'Proxy Rush publishes no OpenAPI, so nothing was derived from securitySchemes. This profile is read from the gateway/API docs and the AI agents (MCP) page. Three surfaces authenticate differently: the proxy gateway (username/password or whitelisted IP), the Token API (bearer token with prefix pfk_), and the remote MCP server (OAuth 2.1 with PKCE, or a dashboard access key sent as a bearer token).'
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Proxy Rush Authentication
name_suffix: Authentication
oauth_flows: []
overview: Proxy Rush declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Proxy Rush
provider_slug: proxyrush-io
scheme_count: 5
schemes:
- docs: https://proxyrush.io/en/docs
  header: 'Authorization: Bearer pfk_YOUR_TOKEN'
  name: Token API bearer token
  provisioning: Automate your operation with tokens created in the dashboard, under Settings → API. The token is shown once and stored as a hash.
  scheme: bearer
  surface: https://proxyrush.io/api/v1
  token_prefix: pfk_
  type: http
- docs: https://proxyrush.io/en/ai-agents
  flow: authorization_code
  name: MCP OAuth sign-in
  notes: Sign-in OAuth 2.1 with PKCE. The app identifies itself with a Client ID Metadata Document. Apps that only use Dynamic Client Registration can't connect yet. Access lasts 24 hours, and the app renews it on its own when you use it. After 30 days without a renewal, connect again.
  surface: https://proxyrush.io/mcp
  type: oauth2
- docs: https://proxyrush.io/en/ai-agents
  name: MCP access key
  notes: 'For automations with no browser: Authorization: Bearer with the key created in the dashboard. It doesn''t expire and works until you revoke it.'
  scheme: bearer
  surface: https://proxyrush.io/mcp
  type: http
- docs: https://proxyrush.io/en/docs
  name: Proxy gateway username and password
  notes: 'Default method: send your proxy user credentials on every connection (Proxy-Authorization for HTTP, or in the URL).'
  surface: gate.proxyrush.io:7000
  type: proxy-basic
- docs: https://proxyrush.io/en/docs
  name: Proxy gateway whitelisted IP
  notes: Add your servers' outbound IPs in the dashboard, under Settings → Whitelisted IPs, and connect without a password.
  surface: gate.proxyrush.io:7000
  type: ip-allowlist
slug: proxyrush-io-authentication
source_filename: proxyrush-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://proxyrush.io/en/docs\ndocs: https://proxyrush.io/en/docs\ndescription: >-\n  Proxy Rush publishes no OpenAPI, so nothing was derived from securitySchemes. This profile is read\n  from the gateway/API docs and the AI agents (MCP) page. Three surfaces authenticate differently: the\n  proxy gateway (username/password or whitelisted IP), the Token API (bearer token with prefix pfk_),\n  and the remote MCP server (OAuth 2.1 with PKCE, or a dashboard access key sent as a bearer token).\nschemes:\n- name: Token API bearer token\n  type: http\n  scheme: bearer\n  surface: https://proxyrush.io/api/v1\n  token_prefix: pfk_\n  header: 'Authorization: Bearer pfk_YOUR_TOKEN'\n  provisioning: \"Automate your operation with tokens created in the dashboard, under Settings → API. The token is shown once and stored as a hash.\"\n  docs: https://proxyrush.io/en/docs\n- name: MCP OAuth sign-in\n  type: oauth2\n  surface: https://proxyrush.io/mcp\n\
  \  flow: authorization_code\n  notes: \"Sign-in OAuth 2.1 with PKCE. The app identifies itself with a Client ID Metadata Document. Apps that only use Dynamic Client Registration can't connect yet. Access lasts 24 hours, and the app renews it on its own when you use it. After 30 days without a renewal, connect again.\"\n  docs: https://proxyrush.io/en/ai-agents\n- name: MCP access key\n  type: http\n  scheme: bearer\n  surface: https://proxyrush.io/mcp\n  notes: \"For automations with no browser: Authorization: Bearer with the key created in the dashboard. It doesn't expire and works until you revoke it.\"\n  docs: https://proxyrush.io/en/ai-agents\n- name: Proxy gateway username and password\n  type: proxy-basic\n  surface: gate.proxyrush.io:7000\n  notes: \"Default method: send your proxy user credentials on every connection (Proxy-Authorization for HTTP, or in the URL).\"\n  docs: https://proxyrush.io/en/docs\n- name: Proxy gateway whitelisted IP\n  type: ip-allowlist\n  surface: gate.proxyrush.io:7000\n\
  \  notes: \"Add your servers' outbound IPs in the dashboard, under Settings → Whitelisted IPs, and connect without a password.\"\n  docs: https://proxyrush.io/en/docs\n"
source_yaml_url: https://artifacts.apis.io/proxyrush-io/authentication/proxyrush-io-authentication.yml
summary_line: 5 schemes
tags:
- Company
- Proxies
- Residential Proxies
- Web Scraping
- Networking
- MCP
- AI Agents
---
