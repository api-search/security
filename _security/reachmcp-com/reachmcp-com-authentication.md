---
anonymous_access: false
api_key_in: []
api_specs:
- filename: reachmcp-com-jobs-api-openapi.yml
  format: yaml
  label: ReachMCP Jobs API
  slug: reachmcp-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-jobs-api-openapi.yml
- filename: reachmcp-com-linkedin-account-api-openapi.yml
  format: yaml
  label: ReachMCP LinkedIn – Account API
  slug: reachmcp-com-linkedin-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-linkedin-account-api-openapi.yml
- filename: reachmcp-com-linkedin-accounts-api-openapi.yml
  format: yaml
  label: ReachMCP Linkedin Accounts API
  slug: reachmcp-com-linkedin-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-linkedin-accounts-api-openapi.yml
- filename: reachmcp-com-linkedin-connections-api-openapi.yml
  format: yaml
  label: ReachMCP LinkedIn – Connections API
  slug: reachmcp-com-linkedin-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-linkedin-connections-api-openapi.yml
- filename: reachmcp-com-linkedin-inbox-api-openapi.yml
  format: yaml
  label: ReachMCP LinkedIn – Inbox API
  slug: reachmcp-com-linkedin-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-linkedin-inbox-api-openapi.yml
- filename: reachmcp-com-linkedin-posts-api-openapi.yml
  format: yaml
  label: ReachMCP LinkedIn – Posts API
  slug: reachmcp-com-linkedin-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-linkedin-posts-api-openapi.yml
- filename: reachmcp-com-linkedin-profiles-api-openapi.yml
  format: yaml
  label: ReachMCP LinkedIn – Profiles API
  slug: reachmcp-com-linkedin-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-linkedin-profiles-api-openapi.yml
- filename: reachmcp-com-linkedin-publishing-api-openapi.yml
  format: yaml
  label: ReachMCP LinkedIn – Publishing API
  slug: reachmcp-com-linkedin-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-linkedin-publishing-api-openapi.yml
- filename: reachmcp-com-linkedin-sales-navigator-api-openapi.yml
  format: yaml
  label: ReachMCP LinkedIn – Sales Navigator API
  slug: reachmcp-com-linkedin-sales-navigator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-linkedin-sales-navigator-api-openapi.yml
- filename: reachmcp-com-webhooks-api-openapi.yml
  format: yaml
  label: ReachMCP Webhooks API
  slug: reachmcp-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods for ReachMCP
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: ReachMCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: ReachMCP declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: ReachMCP
provider_slug: reachmcp-com
scheme_count: 3
schemes:
- evidence: Claude, ChatGPT and Cursor authenticate with OAuth (a Reach login page opens; nothing to paste).
  how_to_obtain: Via the Reach login page that opens during authentication.
  name: OAuth
  type: oauth2
- evidence: Every request carries `X-API-Key`.
  header: X-API-Key
  how_to_obtain: Create an API key in the Reach app under **API & MCP**.
  location: header
  name: API Key (header)
  type: apiKey
- evidence: 'Clients without OAuth can append an API key: `https://app.reachmcp.com/mcp?api_key=mcp_…`'
  how_to_obtain: Create an API key in the Reach app under **API & MCP**.
  location: query
  name: API Key (query)
  type: apiKey
slug: reachmcp-com-authentication
source_filename: reachmcp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.reachmcp.com/docs/quickstart.md
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.reachmcp.com/docs/quickstart.md\nsources:\n- https://www.reachmcp.com/docs/quickstart.md\ndescription: Authentication methods for ReachMCP\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: Claude, ChatGPT and Cursor authenticate with OAuth (a Reach login page opens; nothing to paste).\n  how_to_obtain: Via the Reach login page that opens during authentication.\n- type: apiKey\n  name: API Key (header)\n  evidence: Every request carries `X-API-Key`.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create an API key in the Reach app under **API & MCP**.\n- type: apiKey\n  name: API Key (query)\n  evidence: 'Clients without OAuth can append an API key: `https://app.reachmcp.com/mcp?api_key=mcp_…`'\n  location: query\n  how_to_obtain: Create an API key in the Reach app under **API & MCP**.\ndocs: https://www.reachmcp.com/docs/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/reachmcp-com/authentication/reachmcp-com-authentication.yml
summary_line: 3 schemes
tags:
- AI Integration
- Agency Tools
- Sales Prospecting
- CRM Integration
---
