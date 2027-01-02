---
anonymous_access: false
api_key_in: []
api_specs:
- filename: checkview-io-admin-api-openapi.yml
  format: yaml
  label: CheckView Admin API
  slug: checkview-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-admin-api-openapi.yml
- filename: checkview-io-app-api-openapi.yml
  format: yaml
  label: CheckView App API
  slug: checkview-io-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-app-api-openapi.yml
- filename: checkview-io-health-api-openapi.yml
  format: yaml
  label: CheckView Health API
  slug: checkview-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-health-api-openapi.yml
- filename: checkview-io-notifications-api-openapi.yml
  format: yaml
  label: CheckView Notifications API
  slug: checkview-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-notifications-api-openapi.yml
- filename: checkview-io-organizations-api-openapi.yml
  format: yaml
  label: CheckView Organizations API
  slug: checkview-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-organizations-api-openapi.yml
- filename: checkview-io-personal-access-tokens-api-openapi.yml
  format: yaml
  label: CheckView Personal Access Tokens API
  slug: checkview-io-personal-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-personal-access-tokens-api-openapi.yml
- filename: checkview-io-reference-data-api-openapi.yml
  format: yaml
  label: CheckView Reference Data API
  slug: checkview-io-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-reference-data-api-openapi.yml
- filename: checkview-io-settings-api-openapi.yml
  format: yaml
  label: CheckView Settings API
  slug: checkview-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-settings-api-openapi.yml
- filename: checkview-io-team-api-openapi.yml
  format: yaml
  label: CheckView Team API
  slug: checkview-io-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-team-api-openapi.yml
- filename: checkview-io-test-flow-types-api-openapi.yml
  format: yaml
  label: CheckView Test Flow Types API
  slug: checkview-io-test-flow-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-test-flow-types-api-openapi.yml
- filename: checkview-io-test-flows-api-openapi.yml
  format: yaml
  label: CheckView Test Flows API
  slug: checkview-io-test-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-test-flows-api-openapi.yml
- filename: checkview-io-test-runs-api-openapi.yml
  format: yaml
  label: CheckView Test Runs API
  slug: checkview-io-test-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-test-runs-api-openapi.yml
- filename: checkview-io-users-api-openapi.yml
  format: yaml
  label: CheckView Users API
  slug: checkview-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-users-api-openapi.yml
- filename: checkview-io-ux-audits-api-openapi.yml
  format: yaml
  label: CheckView UX Audits API
  slug: checkview-io-ux-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-ux-audits-api-openapi.yml
- filename: checkview-io-websites-api-openapi.yml
  format: yaml
  label: CheckView Websites API
  slug: checkview-io-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-websites-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: CheckView Authentication
name_suffix: Authentication
oauth_flows: []
overview: CheckView declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: CheckView
provider_slug: checkview-io
scheme_count: 3
schemes:
- description: Created at Settings → API Tokens by organization admins; shown once; tokens expire after one year; optional scopes.
  docs: https://checkview.io/docs/rest-api-getting-started/
  header: Authorization
  in: header
  name: Personal Access Token
  prefix: cvpat_
  scheme: bearer
  type: http
- bearerFormat: JWT
  description: Security scheme declared in the published OpenAPI (dashboard session JWT).
  name: JWT-auth
  scheme: bearer
  source: openapi/checkview-io-openapi.yml
  type: http
- authorization_servers:
  - https://app.checkview.io
  description: Remote MCP connections sign in to CheckView via OAuth; connections end after 90 days without use.
  docs: https://checkview.io/docs/checkview-mcp-server/
  name: MCP OAuth
  scopes:
  - checkview
  - offline_access
  surface: https://mcp.checkview.io/mcp
  type: oauth2
slug: checkview-io-authentication
source_filename: checkview-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://checkview.io/docs/rest-api-getting-started/\n- https://checkview.io/docs/checkview-mcp-server/\n- openapi/checkview-io-openapi.yml\ndocs: https://checkview.io/docs/rest-api-getting-started/\nschemes:\n- name: Personal Access Token\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  prefix: cvpat_\n  description: Created at Settings → API Tokens by organization admins; shown once; tokens expire after one year; optional\n    scopes.\n  docs: https://checkview.io/docs/rest-api-getting-started/\n- name: JWT-auth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Security scheme declared in the published OpenAPI (dashboard session JWT).\n  source: openapi/checkview-io-openapi.yml\n- name: MCP OAuth\n  type: oauth2\n  surface: https://mcp.checkview.io/mcp\n  authorization_servers:\n  - https://app.checkview.io\n  scopes:\n  - checkview\n  - offline_access\n  description: Remote MCP\
  \ connections sign in to CheckView via OAuth; connections end after 90 days without use.\n  docs: https://checkview.io/docs/checkview-mcp-server/\nsummary: Bearer Personal Access Tokens (cvpat_) for the REST API and the stdio MCP server; OAuth for the remote MCP server.\n"
source_yaml_url: https://artifacts.apis.io/checkview-io/authentication/checkview-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Testing
- Browser Testing
- WordPress
- WooCommerce
- Monitoring
- Quality Assurance
- MCP
---
