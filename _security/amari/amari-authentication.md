---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Amari Authentication
name_suffix: Authentication
oauth_flows: []
overview: Amari declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Amari
provider_slug: amari
scheme_count: 1
schemes:
- applies_to: Amari MCP Server (remote; endpoint link issued by the Amari team on request)
  evidence:
  - Get your link — Request access from the Amari team.
  - Sign in — Authenticate with your company’s approved credentials.
  - Data access is strictly tenant-scoped with mandatory server-side permission enforcement. Every user is authenticated with dedicated scoped token.
  - You might need to request access, like eAdaptor username and Enterprise ID, from your Cargowise administrator.
  name: Amari MCP Server sign-in
  note: The page does not say whether the sign-in is OAuth 2.0 or another mechanism; nothing was called to find out.
  type: unspecified
slug: amari-authentication
source_filename: amari-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://amari.ai/tools\ndocs: https://amari.ai/tools\nsummary: Amari publishes no API reference or OpenAPI. The only authentication it describes is for the Amari MCP Server, where access is by request and each user signs in with company credentials and gets a dedicated scoped token. No scheme names, token formats, OAuth endpoints or scope strings are published.\nschemes:\n- name: Amari MCP Server sign-in\n  type: unspecified\n  applies_to: Amari MCP Server (remote; endpoint link issued by the Amari team on request)\n  evidence:\n  - \"Get your link — Request access from the Amari team.\"\n  - \"Sign in — Authenticate with your company’s approved credentials.\"\n  - \"Data access is strictly tenant-scoped with mandatory server-side permission enforcement. Every user is authenticated with dedicated scoped token.\"\n  - \"You might need to request access, like eAdaptor username and Enterprise ID, from your Cargowise administrator.\"\
  \n  note: The page does not say whether the sign-in is OAuth 2.0 or another mechanism; nothing was called to find out.\n"
source_yaml_url: https://artifacts.apis.io/amari/authentication/amari-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Customs Brokerage
- Global Trade
- Logistics
- Supply Chain
- Document Processing
- MCP
---
