---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Aethyn Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aethyn declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Aethyn
provider_slug: aethyn-io
scheme_count: 1
schemes:
- description: One canonical credential pair per account from the dashboard Aethyn Credentials card; base username of the form aethyn-XXXXX plus a generated password. Targeting directives (country, city, ISP, session, lifetime) are appended to the username with hyphen separators.
  hosts:
  - proxy.aethyn.io:2099 (Premium HTTP/HTTPS)
  - proxy.aethyn.io:1099 (Premium SOCKS5)
  - proxy.aethyn.io:5499 (Elite HTTP/HTTPS)
  - proxy.aethyn.io:3499 (Elite SOCKS5)
  in: Proxy-Authorization header
  name: proxy-basic
  scheme: basic
  type: http
slug: aethyn-io-authentication
source_filename: aethyn-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Aethyn authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://www.aethyn.io/docs/authentication\ndocs: https://www.aethyn.io/docs/authentication\nsummary: Standard HTTP proxy authentication -- username:password sent in the Proxy-Authorization header. No SDK, no token exchange, no separate API key.\nschemes:\n- name: proxy-basic\n  type: http\n  scheme: basic\n  in: Proxy-Authorization header\n  description: One canonical credential pair per account from the dashboard Aethyn Credentials card; base username of the form aethyn-XXXXX plus a generated password. Targeting directives (country, city, ISP, session, lifetime) are appended to the username with hyphen separators.\n  hosts:\n  - proxy.aethyn.io:2099 (Premium HTTP/HTTPS)\n  - proxy.aethyn.io:1099 (Premium SOCKS5)\n  - proxy.aethyn.io:5499 (Elite HTTP/HTTPS)\n  - proxy.aethyn.io:3499 (Elite SOCKS5)\nrotation: Dashboard Reset password generates a new secret and invalidates the old one immediately;\
  \ active connections using the old password drop within ~60 seconds (credential cache TTL).\nplanned:\n- IP allowlist (coming soon) -- authorize by source IP without credentials; early access via support@aethyn.io.\n"
source_yaml_url: https://artifacts.apis.io/aethyn-io/authentication/aethyn-io-authentication.yml
summary_line: 1 scheme
tags:
- Residential Proxies
- Proxies
- Web Scraping
- Data Collection
- MCP
- SDK
- Anti-Bot
---
