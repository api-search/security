---
anonymous_access: false
api_key_in: []
api_specs:
- filename: gorunner-io-connections-api-openapi.yml
  format: yaml
  label: GoRunner Connections API
  slug: gorunner-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-connections-api-openapi.yml
- filename: gorunner-io-editor-internals-api-openapi.yml
  format: yaml
  label: GoRunner Editor Internals API
  slug: gorunner-io-editor-internals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-editor-internals-api-openapi.yml
- filename: gorunner-io-embed-accounts-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: accounts API'
  slug: gorunner-io-embed-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-accounts-api-openapi.yml
- filename: gorunner-io-embed-ai-apps-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: AI apps API'
  slug: gorunner-io-embed-ai-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-ai-apps-api-openapi.yml
- filename: gorunner-io-embed-people-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: people API'
  slug: gorunner-io-embed-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-people-api-openapi.yml
- filename: gorunner-io-embed-product-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: product API'
  slug: gorunner-io-embed-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-product-api-openapi.yml
- filename: gorunner-io-embed-sign-in-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: sign-in API'
  slug: gorunner-io-embed-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-sign-in-api-openapi.yml
- filename: gorunner-io-folders-api-openapi.yml
  format: yaml
  label: GoRunner Folders API
  slug: gorunner-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-folders-api-openapi.yml
- filename: gorunner-io-lifecycle-api-openapi.yml
  format: yaml
  label: GoRunner Lifecycle API
  slug: gorunner-io-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-lifecycle-api-openapi.yml
- filename: gorunner-io-pieces-api-openapi.yml
  format: yaml
  label: GoRunner Pieces API
  slug: gorunner-io-pieces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-pieces-api-openapi.yml
- filename: gorunner-io-runs-api-openapi.yml
  format: yaml
  label: GoRunner Runs API
  slug: gorunner-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-runs-api-openapi.yml
- filename: gorunner-io-service-api-openapi.yml
  format: yaml
  label: GoRunner Service API
  slug: gorunner-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-service-api-openapi.yml
- filename: gorunner-io-templates-api-openapi.yml
  format: yaml
  label: GoRunner Templates API
  slug: gorunner-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-templates-api-openapi.yml
- filename: gorunner-io-workflows-api-openapi.yml
  format: yaml
  label: GoRunner Workflows API
  slug: gorunner-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-workflows-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: GoRunner Authentication
name_suffix: Authentication
oauth_flows: []
overview: GoRunner secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: GoRunner
provider_slug: gorunner-io
scheme_count: 1
schemes:
- description: 'An API token: `Authorization: Bearer grt_…`. Make one in the app under Settings › Workspace › API tokens; the raw value is shown once. Scopes confine the token — see `x-permission` on each operation.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/gorunner-io-openapi.yml
  - openapi/gorunner-io-partner-api-openapi.yml
  type: http
slug: gorunner-io-authentication
source_filename: gorunner-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.gorunner.io/api/authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'An API token: `Authorization: Bearer grt_…`. Make one in the app under Settings › Workspace › API tokens; the raw value is shown once. Scopes confine the token — see `x-permission` on each\n    operation.'\n  sources:\n  - openapi/gorunner-io-openapi.yml\n  - openapi/gorunner-io-partner-api-openapi.yml\ndocs: https://docs.gorunner.io/api/authentication\ntoken_formats:\n- prefix: grt_\n  use: API token for the REST API; grt_ and 40 hexadecimal characters, shown once (Cloud/Self-hosted). Embed tokens expire after 7 to 365 days, 90 by default.\n- prefix: gra_ / grr_\n  use: An AI app’s access and refresh tokens from OAuth sign-in; work only on the MCP servers, never on the REST API.\n- prefix: gre_\n  use: Partner key for the Partner API (embed); optional scopes such as runs:read.\n\
  - prefix: grl_ / gri_\n  use: Embed login code and session.\npermissions_model: Each token holds the permissions it was made with (x-permission on each operation); see scopes/gorunner-io-scopes.yml.\noauth:\n  docs: https://docs.gorunner.io/mcp/oauth\n  applies_to: MCP servers (/mcp/build, /mcp/tools) only\n  profile: OAuth 2.1 with discovery, PKCE (S256 only) and dynamic client registration\n  discovery:\n  - /.well-known/oauth-protected-resource (RFC 9728)\n  - /.well-known/oauth-authorization-server (RFC 8414)\n  authorize_endpoint: /oauth/authorize\nrefusals:\n- status: 401\n  code: UNAUTHORIZED\n- status: 403\n  code: FORBIDDEN\n  note: details.permission names the missing permission\n- status: 404\n  code: NOT_FOUND\n  note: another workspace’s resources answer 404, never 403\n"
source_yaml_url: https://artifacts.apis.io/gorunner-io/authentication/gorunner-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Workflow Automation
- AI Agents
- MCP
- Integrations
- Low Code
- Self-Hosted
- Developer Tools
---
