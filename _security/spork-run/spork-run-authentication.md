---
anonymous_access: false
api_key_in: []
api_specs:
- filename: spork-run-account-pricing-api-openapi.yml
  format: yaml
  label: Spork Account & Pricing API
  slug: spork-run-account-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-account-pricing-api-openapi.yml
- filename: spork-run-api-keys-api-openapi.yml
  format: yaml
  label: Spork API Keys API
  slug: spork-run-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-api-keys-api-openapi.yml
- filename: spork-run-billing-api-openapi.yml
  format: yaml
  label: Spork Billing API
  slug: spork-run-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-billing-api-openapi.yml
- filename: spork-run-jobs-api-openapi.yml
  format: yaml
  label: Spork Jobs API
  slug: spork-run-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-jobs-api-openapi.yml
- filename: spork-run-mcp-connections-api-openapi.yml
  format: yaml
  label: Spork MCP Connections API
  slug: spork-run-mcp-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-mcp-connections-api-openapi.yml
- filename: spork-run-system-api-openapi.yml
  format: yaml
  label: Spork System API
  slug: spork-run-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-system-api-openapi.yml
- filename: spork-run-team-api-openapi.yml
  format: yaml
  label: Spork Team API
  slug: spork-run-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-team-api-openapi.yml
- filename: spork-run-tools-api-openapi.yml
  format: yaml
  label: Spork Tools API
  slug: spork-run-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-tools-api-openapi.yml
- filename: spork-run-try-sandbox-api-openapi.yml
  format: yaml
  label: Spork Try Sandbox API
  slug: spork-run-try-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-try-sandbox-api-openapi.yml
- filename: spork-run-webhooks-api-openapi.yml
  format: yaml
  label: Spork Webhooks API
  slug: spork-run-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-webhooks-api-openapi.yml
auth_types: []
description: Spork supports static API keys and OAuth 2.1 access tokens.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Spork Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spork declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Spork
provider_slug: spork-run
scheme_count: 2
schemes:
- evidence: 'Pass your API key on any https://api.spork.run/v1/* request using either header: Authorization: Bearer spork_live_...'
  header: Authorization
  how_to_obtain: Create a spork_live_* key in the dashboard or via POST /v1/keys.
  location: header
  name: Authorization Bearer API Key
  type: apiKey
- evidence: Spork's hosted MCP server (https://mcp.spork.run/mcp) runs as an isolated OAuth 2.1 service ...
  how_to_obtain: Connect an AI agent via the MCP OAuth consent flow at spork.run/oauth/consent.
  name: MCP OAuth 2.1
  type: oauth2
slug: spork-run-authentication
source_filename: spork-run-authentication.yml
source_heading: Authentication Profile
source_url: https://spork.run/docs/authentication
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://spork.run/docs/authentication\nsources:\n- https://spork.run/docs/authentication\n- https://spork.run/docs/quickstart\ndescription: Spork supports static API keys and OAuth 2.1 access tokens.\nschemes:\n- type: apiKey\n  name: Authorization Bearer API Key\n  evidence: 'Pass your API key on any https://api.spork.run/v1/* request using either header: Authorization: Bearer spork_live_...'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a spork_live_* key in the dashboard or via POST /v1/keys.\n- type: oauth2\n  name: MCP OAuth 2.1\n  evidence: Spork's hosted MCP server (https://mcp.spork.run/mcp) runs as an isolated OAuth 2.1 service ...\n  how_to_obtain: Connect an AI agent via the MCP OAuth consent flow at spork.run/oauth/consent.\ndocs: https://spork.run/docs/authentication\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/spork-run/authentication/spork-run-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Media
- Artificial Intelligence
---
