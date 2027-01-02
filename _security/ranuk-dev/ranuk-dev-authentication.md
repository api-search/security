---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: none
name: Ranuk Web Accessibility & AST Security Auditor Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ranuk Web Accessibility & AST Security Auditor declares 0 security scheme(s) across its OpenAPI definitions.
provider_name: Ranuk Web Accessibility & AST Security Auditor
provider_slug: ranuk-dev
scheme_count: 0
schemes: []
slug: ranuk-dev-authentication
source_filename: ranuk-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: none\nsource: https://audit.ranuk.dev/.well-known/mcp.json\nschemes: []\nsummary: No authentication scheme is documented for the remote MCP server. The registry entry (server.json in\n  github.com/RanuK12/ADA-Audits) declares a streamable-http remote with no headers or auth, and the MCP discovery\n  document lists the wcag_quick_scan tool with no auth block. Paid unlocks are settled out of band - a Stripe\n  checkout link returned by the tool, and an x402_settlement block (network base-mainnet, chain_id 8453) advertised\n  in the discovery document. No API keys, OAuth or OpenAPI securitySchemes are published.\ndocs: null\nevidence:\n- url: https://audit.ranuk.dev/.well-known/mcp.json\n  status: 200\n- url: https://raw.githubusercontent.com/RanuK12/ADA-Audits/main/server.json\n  status: 200\n"
source_yaml_url: https://artifacts.apis.io/ranuk-dev/authentication/ranuk-dev-authentication.yml
summary_line: 0 schemes
tags:
- Company
- Accessibility
- WCAG
- ADA Compliance
- European Accessibility Act
- Security Auditing
- MCP
- Compliance
---
