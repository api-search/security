---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CookiePilot Authentication
name_suffix: Authentication
oauth_flows: []
overview: CookiePilot declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: CookiePilot
provider_slug: cookiepilot-io
scheme_count: 3
schemes:
- docs: https://cookiepilot.io/en/mcp
  name: none (MCP server)
  note: '"Streamable HTTP, no login and no key."'
  surface: https://mcp.cookiepilot.io/mcp
  type: none
- docs: https://cookiepilot.io/en/mcp
  in: tool argument
  lifetime: 24 hours after the user confirms by e-mail
  name: setup_token
  surface: MCP tools check_account_status, list_domains, add_domain, configure_banner, verify_installation, scan_cookies, start_checkout, get_install_snippet
  type: bearer-parameter
- docs: https://cookiepilot.io/en/docs
  in: script attribute data-cpkey or query parameter cpkey
  name: site key
  note: A public per-domain identifier embedded in the page, copied from the dashboard.
  prefix: cp_live_
  surface: https://cdn.cookiepilot.io/cookiepilot.js
  type: apiKey
slug: cookiepilot-io-authentication
source_filename: cookiepilot-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://cookiepilot.io/en/mcp\n- https://cookiepilot.io/en/docs\n- https://cookiepilot.io/en/integrations/react-nextjs\nsummary: The remote MCP server takes no authentication; account-scoped tools use a short-lived setup_token issued by create_account after the user confirms by e-mail. The browser widget is identified by a per-domain site key (cp_live_...). No public REST API or OAuth flow is documented.\nschemes:\n- name: none (MCP server)\n  type: none\n  surface: https://mcp.cookiepilot.io/mcp\n  docs: https://cookiepilot.io/en/mcp\n  note: '\"Streamable HTTP, no login and no key.\"'\n- name: setup_token\n  type: bearer-parameter\n  in: tool argument\n  surface: MCP tools check_account_status, list_domains, add_domain, configure_banner, verify_installation, scan_cookies, start_checkout, get_install_snippet\n  lifetime: 24 hours after the user confirms by e-mail\n  docs: https://cookiepilot.io/en/mcp\n- name: site key\n\
  \  type: apiKey\n  in: script attribute data-cpkey or query parameter cpkey\n  prefix: cp_live_\n  surface: https://cdn.cookiepilot.io/cookiepilot.js\n  docs: https://cookiepilot.io/en/docs\n  note: A public per-domain identifier embedded in the page, copied from the dashboard.\ndocs: https://cookiepilot.io/en/mcp\n"
source_yaml_url: https://artifacts.apis.io/cookiepilot-io/authentication/cookiepilot-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Consent Management
- Cookies
- GDPR
- Privacy
- Google Consent Mode
- MCP
- Compliance
---
