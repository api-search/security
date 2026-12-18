---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Goodfin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Goodfin declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Goodfin
provider_slug: goodfin
scheme_count: 1
schemes:
- description: Sign in with your Goodfin email and password. The first time Claude looks something up in Goodfin, it asks your permission (Allow once or Always allow). Available to accredited members. Claude can only see what your Goodfin account can see, and it can't make changes.
  name: goodfin-member-sign-in
  non_interactive: false
  protocol: unspecified
  surface: Goodfin MCP connector (Claude / ChatGPT)
  type: interactive-user-login
slug: goodfin-authentication
source_filename: goodfin-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://www.goodfin.com/mcp\ndocs: https://www.goodfin.com/mcp\nnote: Goodfin publishes no API auth reference or securitySchemes. The MCP connector page describes only an\n  interactive end-user sign-in through the AI client's connector flow. It does not name the protocol (for\n  example OAuth), any scopes, API keys or a non-interactive option, so none is recorded here.\nschemes:\n- name: goodfin-member-sign-in\n  type: interactive-user-login\n  surface: Goodfin MCP connector (Claude / ChatGPT)\n  description: Sign in with your Goodfin email and password. The first time Claude looks something up in Goodfin,\n    it asks your permission (Allow once or Always allow). Available to accredited members. Claude can only see\n    what your Goodfin account can see, and it can't make changes.\n  protocol: unspecified\n  non_interactive: false\n"
source_yaml_url: https://artifacts.apis.io/goodfin/authentication/goodfin-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Wealth Management
- Private Markets
- Pre-IPO Investing
- Artificial Intelligence
- Fintech
- Model Context Protocol
---
