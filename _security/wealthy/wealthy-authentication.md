---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Wealthy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wealthy declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Wealthy
provider_slug: wealthy
scheme_count: 2
schemes:
- credential_holder: Wealthy trading-account holder (https://www.wealthy.in/broking)
  description: The MCP server opens a browser to https://api.wealthy.in/wealthyauth/dashboard/login/?redirect_url=<local callback>; the Wealthy trading-account holder logs in, the callback receives an authorization_token query parameter, which the client exchanges (POST https://api.wealthy.in/wealthyauth/dashboard/fetch-internal-token-details/) for a token. That token is sent as the raw value of the Authorization header (no Bearer prefix in the source) on every broking API call (internal/falcon/falcon.go).
  header: Authorization
  in: header
  interactive: true
  name: wealthy-browser-login-token
  non_interactive: false
  scheme: custom
  type: http
- description: A websocket token for the price/order-update stream is fetched with GET https://api.wealthy.in/broking/api/v0/auth/oms/token/ using the same Authorization header (internal/falcon/falcon.go).
  name: websocket-oms-token
  scheme: custom
  type: http
slug: wealthy-authentication
source_filename: wealthy-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://github.com/wealthy/wealthy-mcp/blob/master/internal/auth.go\ndocs: https://github.com/wealthy/wealthy-mcp#readme\nnote: Wealthy publishes no API documentation. This profile is read from the source of Wealthy's official open-source MCP server, the only public client of the Wealthy Broking API. No endpoint was called.\nschemes:\n- name: wealthy-browser-login-token\n  type: http\n  scheme: custom\n  in: header\n  header: Authorization\n  description: 'The MCP server opens a browser to https://api.wealthy.in/wealthyauth/dashboard/login/?redirect_url=<local callback>; the Wealthy trading-account holder logs in, the callback receives an authorization_token query parameter, which the client exchanges (POST https://api.wealthy.in/wealthyauth/dashboard/fetch-internal-token-details/) for a token. That token is sent as the raw value of the Authorization header (no Bearer prefix in the source) on every broking API call (internal/falcon/falcon.go).'\n\
  \  interactive: true\n  non_interactive: false\n  credential_holder: Wealthy trading-account holder (https://www.wealthy.in/broking)\n- name: websocket-oms-token\n  type: http\n  scheme: custom\n  description: 'A websocket token for the price/order-update stream is fetched with GET https://api.wealthy.in/broking/api/v0/auth/oms/token/ using the same Authorization header (internal/falcon/falcon.go).'\napi_keys: none published\noauth2: not documented\n"
source_yaml_url: https://artifacts.apis.io/wealthy/authentication/wealthy-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Fintech
- Wealth Management
- Mutual Funds
- Financial Advisors
- India
- Investing
---
