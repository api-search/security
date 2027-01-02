---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AlgoTest Authentication
name_suffix: Authentication
oauth_flows: []
overview: AlgoTest declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AlgoTest
provider_slug: algotest
scheme_count: 1
schemes:
- applies_to: https://api.algotest.in/mcp
  evidence: Click Add. You are redirected to the AlgoTest login page. ... On the authorization screen, click Allow Access.
  flow: authorization_code (interactive login + consent, as described)
  note: Token endpoint and scopes are not documented; not probed.
  type: oauth2
slug: algotest-authentication
source_filename: algotest-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://docs.algotest.in/AI/MCP/connect-claude-desktop/\ndocs: https://docs.algotest.in/AI/MCP/connect-claude-desktop/\nsummary: The remote MCP server at https://api.algotest.in/mcp is connected as a custom connector; adding it redirects the user to the AlgoTest login page and an authorization screen (\"Allow Access\"), i.e. an interactive OAuth authorization flow on the user's AlgoTest account. No API keys are issued for AlgoTest itself; broker API keys entered in the AlgoTest UI belong to the brokers.\nschemes:\n- type: oauth2\n  flow: authorization_code (interactive login + consent, as described)\n  applies_to: https://api.algotest.in/mcp\n  evidence: Click Add. You are redirected to the AlgoTest login page. ... On the authorization screen, click Allow Access.\n  note: Token endpoint and scopes are not documented; not probed.\n"
source_yaml_url: https://artifacts.apis.io/algotest/authentication/algotest-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Algorithmic Trading
- Backtesting
- Options Trading
- Paper Trading
- Fintech
- India
---
