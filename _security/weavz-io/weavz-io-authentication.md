---
anonymous_access: false
api_key_in: []
api_specs:
- filename: weavz-io-actions-api-openapi.yml
  format: yaml
  label: Weavz Actions API
  slug: weavz-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-actions-api-openapi.yml
- filename: weavz-io-api-keys-api-openapi.yml
  format: yaml
  label: Weavz API Keys API
  slug: weavz-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-api-keys-api-openapi.yml
- filename: weavz-io-approvals-api-openapi.yml
  format: yaml
  label: Weavz Approvals API
  slug: weavz-io-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-approvals-api-openapi.yml
- filename: weavz-io-computer-sessions-api-openapi.yml
  format: yaml
  label: Weavz Computer Sessions API
  slug: weavz-io-computer-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-computer-sessions-api-openapi.yml
- filename: weavz-io-connect-api-openapi.yml
  format: yaml
  label: Weavz Connect API
  slug: weavz-io-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-connect-api-openapi.yml
- filename: weavz-io-connections-api-openapi.yml
  format: yaml
  label: Weavz Connections API
  slug: weavz-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-connections-api-openapi.yml
- filename: weavz-io-end-users-api-openapi.yml
  format: yaml
  label: Weavz End Users API
  slug: weavz-io-end-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-end-users-api-openapi.yml
- filename: weavz-io-input-partials-api-openapi.yml
  format: yaml
  label: Weavz Input Partials API
  slug: weavz-io-input-partials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-input-partials-api-openapi.yml
- filename: weavz-io-integrations-api-openapi.yml
  format: yaml
  label: Weavz Integrations API
  slug: weavz-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-integrations-api-openapi.yml
- filename: weavz-io-mcp-servers-api-openapi.yml
  format: yaml
  label: Weavz MCP Servers API
  slug: weavz-io-mcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-mcp-servers-api-openapi.yml
- filename: weavz-io-skills-api-openapi.yml
  format: yaml
  label: Weavz Skills API
  slug: weavz-io-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-skills-api-openapi.yml
- filename: weavz-io-triggers-api-openapi.yml
  format: yaml
  label: Weavz Triggers API
  slug: weavz-io-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-triggers-api-openapi.yml
- filename: weavz-io-workspace-integrations-api-openapi.yml
  format: yaml
  label: Weavz Workspace Integrations API
  slug: weavz-io-workspace-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-workspace-integrations-api-openapi.yml
- filename: weavz-io-workspaces-api-openapi.yml
  format: yaml
  label: Weavz Workspaces API
  slug: weavz-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-workspaces-api-openapi.yml
auth_types: []
description: Authentication schemes for Weavz API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Weavz Authentication
name_suffix: Authentication
oauth_flows: []
overview: Weavz declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Weavz
provider_slug: weavz-io
scheme_count: 1
schemes:
- evidence: Authenticate with the Weavz API using API keys. All API requests require authentication via an API key passed as a Bearer token in the Authorization header.
  header: Authorization
  how_to_obtain: Create an API key in the Weavz dashboard under Settings > API Keys or programmatically via the API Keys endpoint.
  location: header
  name: API Key
  type: http-bearer
slug: weavz-io-authentication
source_filename: weavz-io-authentication.yml
source_heading: Authentication Profile
source_url: https://weavz.io/docs/guides/api-keys
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://weavz.io/docs/guides/api-keys\nsources:\n- https://weavz.io/docs/guides/api-keys\n- https://weavz.io/docs/guides/custom-oauth-apps\n- https://weavz.io/docs/api-reference/authentication\n- https://weavz.io/docs/api-reference/oauth\ndescription: Authentication schemes for Weavz API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: Authenticate with the Weavz API using API keys. All API requests require authentication via an API key passed as a Bearer token in\n    the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Weavz dashboard under Settings > API Keys or programmatically via the API Keys endpoint.\nnote: No OAuth2 token or authorize URLs are provided on the referenced pages.\ndocs: https://weavz.io/docs/guides/api-keys\n"
source_yaml_url: https://artifacts.apis.io/weavz-io/authentication/weavz-io-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Integration
- Platform
- Software-as-a-Service
- Automation
- Company
---
