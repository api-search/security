---
anonymous_access: false
api_key_in: []
api_specs:
- filename: owlstat-io-openapi-generated.yml
  format: yaml
  label: OwlStat Instagram Analytics API
  slug: instagram-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/owlstat-io/openapi/_ae-authored/owlstat-io-openapi-generated.yml
- filename: owlstat-io-openapi-generated.yml
  format: yaml
  label: OwlStat Instagram Scheduling API
  slug: schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/owlstat-io/openapi/_ae-authored/owlstat-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: OwlStat Authentication
name_suffix: Authentication
oauth_flows: []
overview: OwlStat declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: OwlStat
provider_slug: owlstat-io
scheme_count: 3
schemes:
- applies_to:
  - owlstat-io:instagram-analytics-api
  - owlstat-io:schedule-api
  evidence: Send the key in the apikey header on every request.
  example: 'curl https://api.owlstat.io/api/mcp/accounts -H "apikey: YOUR_API_KEY"'
  header: apikey
  in: header
  name: apiKey
  type: apiKey
- applies_to:
  - owlstat-io:mcp-server
  endpoint: https://mcp.owlstat.io/mcp
  evidence: 'Authorization: Bearer YOUR_API_KEY'
  name: mcpBearer
  scheme: bearer
  source: https://owlstat.io/instagram-mcp/
  type: http
- applies_to:
  - owlstat-io:mcp-server
  evidence: 'Add it and press Connect. OwlStat''s authorization page opens: paste the API key from your OwlStat settings and approve.'
  name: mcpConnectorAuthorization
  note: The MCP comparison table lists setup as "Hosted, API key or OAuth"; the docs do not publish OAuth endpoints or scopes, so no OAuth scope catalog is recorded.
  source: https://owlstat.io/instagram-mcp/
  type: connector-authorization-page
slug: owlstat-io-authentication
source_filename: owlstat-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://owlstat.io/developers/instagram-analytics-api/\ndocs: https://owlstat.io/developers/instagram-analytics-api/\ndocs_related:\n- https://owlstat.io/developers/schedule-api/\n- https://owlstat.io/instagram-mcp/\nsummary: One OwlStat API key (from Settings in the dashboard) authenticates the Instagram Analytics API, the Instagram Scheduling API and the hosted MCP server. REST calls send it in an `apikey` header; MCP clients send it as a Bearer token, or paste it into OwlStat's authorization page when connecting from Claude's connector directory or ChatGPT's Plugins.\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: apikey\n  applies_to: [owlstat-io:instagram-analytics-api, owlstat-io:schedule-api]\n  evidence: Send the key in the apikey header on every request.\n  example: 'curl https://api.owlstat.io/api/mcp/accounts -H \"apikey: YOUR_API_KEY\"'\n- name: mcpBearer\n  type: http\n  scheme: bearer\n  applies_to:\
  \ [owlstat-io:mcp-server]\n  endpoint: https://mcp.owlstat.io/mcp\n  evidence: 'Authorization: Bearer YOUR_API_KEY'\n  source: https://owlstat.io/instagram-mcp/\n- name: mcpConnectorAuthorization\n  type: connector-authorization-page\n  applies_to: [owlstat-io:mcp-server]\n  evidence: \"Add it and press Connect. OwlStat's authorization page opens: paste the API key from your OwlStat settings and approve.\"\n  note: The MCP comparison table lists setup as \"Hosted, API key or OAuth\"; the docs do not publish OAuth endpoints or scopes, so no OAuth scope catalog is recorded.\n  source: https://owlstat.io/instagram-mcp/\nkey_handling:\n- It acts as you: keep it on your server, never in a browser or an app.\n- A key made before August 2026 can be worked out from your email, so it can only read the schedule (Scheduling API answers 403 old_key); make a new key in Settings.\nfailure: 401 when the API key is missing or wrong (plain-text body on the Analytics API).\n"
source_yaml_url: https://artifacts.apis.io/owlstat-io/authentication/owlstat-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Analytics
- Instagram
- TikTok
- Social Media
- Marketing
- White Label
- MCP
---
