---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lemongraph-dev-agents-api-openapi.yml
  format: yaml
  label: Lemongraph Agents API
  slug: lemongraph-dev-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-agents-api-openapi.yml
- filename: lemongraph-dev-allowlist-api-openapi.yml
  format: yaml
  label: Lemongraph Allowlist API
  slug: lemongraph-dev-allowlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-allowlist-api-openapi.yml
- filename: lemongraph-dev-approvals-api-openapi.yml
  format: yaml
  label: Lemongraph Approvals API
  slug: lemongraph-dev-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-approvals-api-openapi.yml
- filename: lemongraph-dev-completed-api-openapi.yml
  format: yaml
  label: Lemongraph Completed API
  slug: lemongraph-dev-completed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-completed-api-openapi.yml
- filename: lemongraph-dev-contacts-api-openapi.yml
  format: yaml
  label: Lemongraph Contacts API
  slug: lemongraph-dev-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-contacts-api-openapi.yml
- filename: lemongraph-dev-entitlement-api-openapi.yml
  format: yaml
  label: Lemongraph Entitlement API
  slug: lemongraph-dev-entitlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-entitlement-api-openapi.yml
- filename: lemongraph-dev-imports-api-openapi.yml
  format: yaml
  label: Lemongraph Imports API
  slug: lemongraph-dev-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-imports-api-openapi.yml
- filename: lemongraph-dev-integrations-api-openapi.yml
  format: yaml
  label: Lemongraph Integrations API
  slug: lemongraph-dev-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-integrations-api-openapi.yml
- filename: lemongraph-dev-jobs-api-openapi.yml
  format: yaml
  label: Lemongraph Jobs API
  slug: lemongraph-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-jobs-api-openapi.yml
- filename: lemongraph-dev-me-api-openapi.yml
  format: yaml
  label: Lemongraph Me API
  slug: lemongraph-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-me-api-openapi.yml
- filename: lemongraph-dev-notes-api-openapi.yml
  format: yaml
  label: Lemongraph Notes API
  slug: lemongraph-dev-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-notes-api-openapi.yml
- filename: lemongraph-dev-onboarding-api-openapi.yml
  format: yaml
  label: Lemongraph Onboarding API
  slug: lemongraph-dev-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-onboarding-api-openapi.yml
- filename: lemongraph-dev-scheduling-api-openapi.yml
  format: yaml
  label: Lemongraph Scheduling API
  slug: lemongraph-dev-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-scheduling-api-openapi.yml
- filename: lemongraph-dev-suggested-api-openapi.yml
  format: yaml
  label: Lemongraph Suggested API
  slug: lemongraph-dev-suggested-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-suggested-api-openapi.yml
- filename: lemongraph-dev-tasks-api-openapi.yml
  format: yaml
  label: Lemongraph Tasks API
  slug: lemongraph-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-tasks-api-openapi.yml
- filename: lemongraph-dev-transcriptions-api-openapi.yml
  format: yaml
  label: Lemongraph Transcriptions API
  slug: lemongraph-dev-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-transcriptions-api-openapi.yml
- filename: lemongraph-dev-up-next-api-openapi.yml
  format: yaml
  label: Lemongraph Up Next API
  slug: lemongraph-dev-up-next-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-up-next-api-openapi.yml
- filename: lemongraph-dev-upload-api-openapi.yml
  format: yaml
  label: Lemongraph Upload API
  slug: lemongraph-dev-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-upload-api-openapi.yml
auth_types: []
description: Authentication schemes for Lemongraph MCP
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Lemongraph Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lemongraph declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Lemongraph
provider_slug: lemongraph-dev
scheme_count: 1
schemes:
- evidence: Tool calls and event subscriptions use OAuth 2.0 + PKCE ( S256 ) with Dynamic Client Registration at POST https://api.lemongraph.dev/api/auth/oauth2/register .
  how_to_obtain: Dynamic Client Registration at POST https://api.lemongraph.dev/api/auth/oauth2/register
  name: OAuth 2.0 PKCE
  type: oauth2
slug: lemongraph-dev-authentication
source_filename: lemongraph-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://www.lemongraph.dev/docs/mcp/reference
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.lemongraph.dev/docs/mcp/reference\nsources:\n- https://www.lemongraph.dev/docs/mcp/reference\n- https://www.lemongraph.dev/blog/claude-usage-limit\n- https://www.lemongraph.dev/agents.md\n- https://www.lemongraph.dev/blog/chief-of-staff-agents\ndescription: Authentication schemes for Lemongraph MCP\nschemes:\n- type: oauth2\n  name: OAuth 2.0 PKCE\n  evidence: Tool calls and event subscriptions use OAuth 2.0 + PKCE ( S256 ) with Dynamic Client Registration at POST https://api.lemongraph.dev/api/auth/oauth2/register\n    .\n  how_to_obtain: Dynamic Client Registration at POST https://api.lemongraph.dev/api/auth/oauth2/register\ndocs: https://www.lemongraph.dev/docs/mcp/reference\n"
source_yaml_url: https://artifacts.apis.io/lemongraph-dev/authentication/lemongraph-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Collaboration
- Productivity
- Platform
---
