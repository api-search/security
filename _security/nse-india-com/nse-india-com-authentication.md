---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: National Stock Exchange of India Authentication
name_suffix: Authentication
oauth_flows: []
overview: National Stock Exchange of India declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: National Stock Exchange of India
provider_slug: nse-india-com
scheme_count: 1
schemes:
- description: 'NSE''s two MCP servers (nse-bhavcopy at https://mcp.nseindia.in/bhavcopy/cm/mcp

    and cm-market at https://mcp.nseindia.in/cmmkt/mcp) expose public end-of-day

    and near-real-time cash-market data and require NO authentication. A client

    connects by adding the MCP server URL as a custom connector in Claude or

    ChatGPT; no account, API key, token or signed request is required to invoke

    any of the 43 documented MCP tools. Transport security is HTTPS (the MCP

    endpoints are published only under https://mcp.nseindia.in/).

    '
  evidence: 'https://www.nseindia.in/nse-mcp states verbatim: "No API key, no sign-up"

    and "Do I need an account or API key? No. The data is free and there is

    nothing to register for."

    '
  name: Public access (no authentication)
  source: https://www.nseindia.in/nse-mcp
  type: none
slug: nse-india-com-authentication
source_filename: nse-india-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.nseindia.in/nse-mcp\nname: NSE India MCP authentication\nschemes:\n  - type: none\n    name: Public access (no authentication)\n    description: |\n      NSE's two MCP servers (nse-bhavcopy at https://mcp.nseindia.in/bhavcopy/cm/mcp\n      and cm-market at https://mcp.nseindia.in/cmmkt/mcp) expose public end-of-day\n      and near-real-time cash-market data and require NO authentication. A client\n      connects by adding the MCP server URL as a custom connector in Claude or\n      ChatGPT; no account, API key, token or signed request is required to invoke\n      any of the 43 documented MCP tools. Transport security is HTTPS (the MCP\n      endpoints are published only under https://mcp.nseindia.in/).\n    evidence: |\n      https://www.nseindia.in/nse-mcp states verbatim: \"No API key, no sign-up\"\n      and \"Do I need an account or API key? No. The data is free and there is\n      nothing to register for.\"\
  \n    source: https://www.nseindia.in/nse-mcp\nsummary: |\n  NSE's two MCP servers (nse-bhavcopy at https://mcp.nseindia.in/bhavcopy/cm/mcp\n  and cm-market at https://mcp.nseindia.in/cmmkt/mcp) expose public end-of-day\n  and near-real-time cash-market data and require NO authentication. The docs\n  state: \"No API key, no sign-up\" and \"Do I need an account or API key? No.\n  The data is free and there is nothing to register for.\" A client connects by\n  adding the MCP server URL as a custom connector in Claude or ChatGPT.\nnotes:\n  - The service is read-only; no account, API key, token or signed request is\n    required to invoke any of the 43 documented MCP tools.\n  - Transport security is HTTPS (the MCP endpoints are published only under\n    https://mcp.nseindia.in/).\ndocs: https://www.nseindia.in/nse-mcp\n"
source_yaml_url: https://artifacts.apis.io/nse-india-com/authentication/nse-india-com-authentication.yml
summary_line: 1 scheme
tags:
- Stock Exchange
- Capital Markets
- Securities
- Trading
- Derivatives
- India
- Financial Services
---
