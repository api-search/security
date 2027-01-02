---
anonymous_access: false
api_key_in: []
api_specs:
- filename: octri-dev-changelog-api-openapi.yml
  format: yaml
  label: Octri Changelog API
  slug: octri-dev-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-changelog-api-openapi.yml
- filename: octri-dev-docs-api-openapi.yml
  format: yaml
  label: Octri Docs API
  slug: octri-dev-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-docs-api-openapi.yml
- filename: octri-dev-github-api-openapi.yml
  format: yaml
  label: Octri GitHub API
  slug: octri-dev-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-github-api-openapi.yml
- filename: octri-dev-mcp-api-openapi.yml
  format: yaml
  label: Octri MCP API
  slug: octri-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-mcp-api-openapi.yml
- filename: octri-dev-meta-api-openapi.yml
  format: yaml
  label: Octri Meta API
  slug: octri-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-meta-api-openapi.yml
- filename: octri-dev-monitoring-api-openapi.yml
  format: yaml
  label: Octri Monitoring API
  slug: octri-dev-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-monitoring-api-openapi.yml
- filename: octri-dev-projects-api-openapi.yml
  format: yaml
  label: Octri Projects API
  slug: octri-dev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-projects-api-openapi.yml
- filename: octri-dev-sdk-api-openapi.yml
  format: yaml
  label: Octri SDK API
  slug: octri-dev-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-sdk-api-openapi.yml
- filename: octri-dev-specs-api-openapi.yml
  format: yaml
  label: Octri Specs API
  slug: octri-dev-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-specs-api-openapi.yml
- filename: octri-dev-status-page-api-openapi.yml
  format: yaml
  label: Octri Status Page API
  slug: octri-dev-status-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-status-page-api-openapi.yml
- filename: octri-dev-webhooks-api-openapi.yml
  format: yaml
  label: Octri Webhooks API
  slug: octri-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-webhooks-api-openapi.yml
auth_types: []
description: How a caller authenticates to Octri's own API and MCP server. The schemes Octri's generated SDKs support for customers' APIs are a product feature and are not listed here.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Octri Authentication
name_suffix: Authentication
oauth_flows: []
overview: Octri declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Octri
provider_slug: octri-dev
scheme_count: 3
schemes:
- applies_to: Octri API
  description: An API key from Settings > API Keys in the Octri dashboard. Scoped to all projects or one project, with an optional expiry date.
  in: header
  key_prefix: ifk_
  name: ApiKeyAuth
  parameter: X-API-Key
  source: openapi/octri-dev-openapi.yml
  type: apiKey
- applies_to: https://mcp.octri.dev/mcp
  flow: authorization_code
  name: MCP OAuth
  pkce: S256
  scopes:
  - docs:read
  - tools:read
  - tools:write
  source: https://mcp.octri.dev/.well-known/oauth-protected-resource/mcp
  type: oauth2
- applies_to: Octri API
  description: octri auth token prints your session's bearer token, so you can capture it in a shell and call the Octri API directly.
  name: CLI session token
  scheme: bearer
  source: https://octri.dev/developers/cli/auth/token
  type: http
slug: octri-dev-authentication
source_filename: octri-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/octri-dev-openapi.yml\n- https://octri.dev/developers/platform/account/api-keys\n- https://octri.dev/developers/mcp/get-started/hosted\n- https://octri.dev/developers/cli/auth/token\ndescription: How a caller authenticates to Octri's own API and MCP server. The schemes Octri's generated SDKs support for customers' APIs are\n  a product feature and are not listed here.\ndocs: https://octri.dev/developers/platform/account/api-keys\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  key_prefix: ifk_\n  applies_to: Octri API\n  description: An API key from Settings > API Keys in the Octri dashboard. Scoped to all projects or one project, with an optional expiry date.\n  source: openapi/octri-dev-openapi.yml\n- name: MCP OAuth\n  type: oauth2\n  flow: authorization_code\n  pkce: S256\n  applies_to: https://mcp.octri.dev/mcp\n  scopes:\n  - docs:read\n  - tools:read\n  - tools:write\n\
  \  source: https://mcp.octri.dev/.well-known/oauth-protected-resource/mcp\n- name: CLI session token\n  type: http\n  scheme: bearer\n  applies_to: Octri API\n  description: octri auth token prints your session's bearer token, so you can capture it in a shell and call the Octri API directly.\n  source: https://octri.dev/developers/cli/auth/token\n"
source_yaml_url: https://artifacts.apis.io/octri-dev/authentication/octri-dev-authentication.yml
summary_line: 3 schemes
tags:
- Company
- OpenAPI
- Documentation
- SDK
- Monitoring
- MCP
- API Tooling
- API Documentation
- SDK Generation
- API Monitoring
- SDK Monitoring
---
