---
anonymous_access: false
api_key_in: []
api_specs:
- filename: parahelp-support-api-api-openapi.yml
  format: yaml
  label: Parahelp Support API
  slug: parahelp-support-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parahelp/openapi/parahelp-support-api-api-openapi.yml
auth_types: []
description: Authentication methods for Parahelp as described in the documentation.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Parahelp Authentication
name_suffix: Authentication
oauth_flows: []
overview: Parahelp declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Parahelp
provider_slug: parahelp
scheme_count: 2
schemes:
- evidence: With MCP Add Parahelp as a remote Streamable HTTP MCP server named Parahelp , at https://external-api.parahelp.com/mcp , signing in with OAuth.
  how_to_obtain: Sign‑in through the MCP server’s OAuth consent page.
  name: OAuth
  type: oauth2
- evidence: Your agent then sends the key as a Bearer token in the Authorization header to the same URL.
  header: Authorization
  how_to_obtain: Create a key in Settings → API keys (Admins only) and use it as a Bearer token.
  location: header
  name: API key
  type: apiKey
slug: parahelp-authentication
source_filename: parahelp-authentication.yml
source_heading: Authentication Profile
source_url: https://parahelp.com/docs/faq/connect-a-custom-agent
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://parahelp.com/docs/faq/connect-a-custom-agent\nsources:\n- https://parahelp.com/docs/faq/connect-a-custom-agent\n- https://parahelp.com/docs/credentials\n- https://parahelp.com/docs/credentials?md\n- https://parahelp.com/agents.md\ndescription: Authentication methods for Parahelp as described in the documentation.\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: With MCP Add Parahelp as a remote Streamable HTTP MCP server named Parahelp , at https://external-api.parahelp.com/mcp , signing in\n    with OAuth.\n  how_to_obtain: Sign‑in through the MCP server’s OAuth consent page.\n- type: apiKey\n  name: API key\n  evidence: Your agent then sends the key as a Bearer token in the Authorization header to the same URL.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in Settings → API keys (Admins only) and use it as a Bearer token.\ndocs: https://parahelp.com/docs/faq/connect-a-custom-agent\n"
source_yaml_url: https://artifacts.apis.io/parahelp/authentication/parahelp-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Customer Service
- AI Agents
- Help Desk
- Ticketing
- MCP
- Automation
---
