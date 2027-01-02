---
anonymous_access: false
api_key_in: []
api_specs:
- filename: warm-io-automation-api-openapi.yml
  format: yaml
  label: Warm Automation API
  slug: warm-io-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warm-io/openapi/warm-io-automation-api-openapi.yml
- filename: warm-io-export-api-openapi.yml
  format: yaml
  label: Warm Export API
  slug: warm-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warm-io/openapi/warm-io-export-api-openapi.yml
- filename: warm-io-handoffs-api-openapi.yml
  format: yaml
  label: Warm Handoffs API
  slug: warm-io-handoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warm-io/openapi/warm-io-handoffs-api-openapi.yml
- filename: warm-io-verification-api-openapi.yml
  format: yaml
  label: Warm Verification API
  slug: warm-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warm-io/openapi/warm-io-verification-api-openapi.yml
auth_types: []
description: Authentication methods for Warm MCP
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Warm Authentication
name_suffix: Authentication
oauth_flows: []
overview: Warm declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Warm
provider_slug: warm-io
scheme_count: 2
schemes:
- evidence: 'Sending Authorization: Bearer with a Warm API key to app.warm.io/mcp exposes the same 4 read-only MCP tools'
  header: Authorization
  how_to_obtain: Create an API key in Warm under Settings → AI & API
  location: header
  name: Bearer API key
  type: http-bearer
- evidence: Free accounts can connect with read-only OAuth to use 4 tools (get_financial_context, get_transactions, request_handoff, and get_handoff_status)
  how_to_obtain: Sign in via hosted OAuth from the Claude or ChatGPT directory
  name: Hosted OAuth
  scopes:
  - read-only
  type: oauth2
slug: warm-io-authentication
source_filename: warm-io-authentication.yml
source_heading: Authentication Profile
source_url: https://warm.io/financial-mcp-server/
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://warm.io/financial-mcp-server/\nsources:\n- https://warm.io/financial-mcp-server/\ndescription: Authentication methods for Warm MCP\nschemes:\n- type: http-bearer\n  name: Bearer API key\n  evidence: 'Sending Authorization: Bearer with a Warm API key to app.warm.io/mcp exposes the same 4 read-only MCP tools'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Warm under Settings → AI & API\n- type: oauth2\n  name: Hosted OAuth\n  evidence: Free accounts can connect with read-only OAuth to use 4 tools (get_financial_context, get_transactions, request_handoff, and get_handoff_status)\n  scopes:\n  - read-only\n  how_to_obtain: Sign in via hosted OAuth from the Claude or ChatGPT directory\ndocs: https://warm.io/financial-mcp-server/\n"
source_yaml_url: https://artifacts.apis.io/warm-io/authentication/warm-io-authentication.yml
summary_line: 2 schemes
tags:
- Personal Finance
- Dashboards
- Banking
- Budgeting
- Artificial Intelligence
---
