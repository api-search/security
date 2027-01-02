---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dockflow-com-documents-api-openapi.yml
  format: yaml
  label: Dockflow Documents API
  slug: dockflow-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-documents-api-openapi.yml
- filename: dockflow-com-tradeflows-api-openapi.yml
  format: yaml
  label: Dockflow Tradeflows API
  slug: dockflow-com-tradeflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-tradeflows-api-openapi.yml
- filename: dockflow-com-upstream-api-openapi.yml
  format: yaml
  label: Dockflow Upstream API
  slug: dockflow-com-upstream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-upstream-api-openapi.yml
- filename: dockflow-com-widget-api-openapi.yml
  format: yaml
  label: Dockflow Widget API
  slug: dockflow-com-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-widget-api-openapi.yml
- filename: dockflow-com-authorize-api-openapi.yml
  format: yaml
  label: Dockflow Authorize API
  slug: dockflow-com-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-authorize-api-openapi.yml
- filename: dockflow-com-callback-api-openapi.yml
  format: yaml
  label: Dockflow Callback API
  slug: dockflow-com-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-callback-api-openapi.yml
- filename: dockflow-com-device-auth-api-openapi.yml
  format: yaml
  label: Dockflow Device Auth API
  slug: dockflow-com-device-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-device-auth-api-openapi.yml
- filename: dockflow-com-dockflow-mcp-proxy-api-openapi.yml
  format: yaml
  label: Dockflow Dockflow MCP Proxy API
  slug: dockflow-com-dockflow-mcp-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-dockflow-mcp-proxy-api-openapi.yml
- filename: dockflow-com-health-api-openapi.yml
  format: yaml
  label: Dockflow Health API
  slug: dockflow-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-health-api-openapi.yml
- filename: dockflow-com-logout-api-openapi.yml
  format: yaml
  label: Dockflow Logout API
  slug: dockflow-com-logout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-logout-api-openapi.yml
- filename: dockflow-com-public-api-openapi.yml
  format: yaml
  label: Dockflow Public API
  slug: dockflow-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-public-api-openapi.yml
- filename: dockflow-com-register-api-openapi.yml
  format: yaml
  label: Dockflow Register API
  slug: dockflow-com-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-register-api-openapi.yml
- filename: dockflow-com-token-api-openapi.yml
  format: yaml
  label: Dockflow Token API
  slug: dockflow-com-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-token-api-openapi.yml
- filename: dockflow-com-well-known-api-openapi.yml
  format: yaml
  label: Dockflow .well Known API
  slug: dockflow-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-well-known-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Dockflow Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dockflow secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Dockflow
provider_slug: dockflow-com
scheme_count: 1
schemes:
- description: An API key, `{env}_{entity-slug}_{secret}`.
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/dockflow-com-v3document-api-openapi.yml
  - openapi/dockflow-com-v3downstream-api-openapi.yml
  - openapi/dockflow-com-v3upstream-api-openapi.yml
  - openapi/dockflow-com-widgetsearch-api-openapi.yml
  type: http
slug: dockflow-com-authentication
source_filename: dockflow-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.dockflow.com/v3/openapi.json; https://docs.dockflow.com/api/authorization/\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  description: An API key, `{env}_{entity-slug}_{secret}`.\n  sources:\n  - openapi/dockflow-com-v3document-api-openapi.yml\n  - openapi/dockflow-com-v3downstream-api-openapi.yml\n  - openapi/dockflow-com-v3upstream-api-openapi.yml\n  - openapi/dockflow-com-widgetsearch-api-openapi.yml\ndocs: https://docs.dockflow.com/api/authorization/\nkey_management:\n  console: https://console.dockflow.com\n  self_serve: true\n  environments:\n  - Production\n  - UAT\n  scopes:\n  - downstream\n  - upstream\n  - widget\n  note: Account holders create keys in the API Console per environment and scope; a widget key cannot combine with other scopes and is exposed in page source. Without\n    an account, contact support@dockflow.com.\n  console_docs: https://docs.dockflow.com/api/console/\n\
  \  key_format: '{env}_{organisation-slug}_{secret}'\n  revocation: Immediate, in the API Console\nmcp:\n  endpoint: https://mcp.dockflow.com/mcp\n  type: oauth2\n  authorization_server: https://mcp.dockflow.com\n  scopes_supported:\n  - read\n  - write\n  - claudeai\n  evidence: https://mcp.dockflow.com/.well-known/oauth-protected-resource\nerrors:\n- status: 401\n  message: Missing or malformed Authorization header.\n- status: 400\n  message: Token format invalid.\n- status: 403\n  message: Token environment (uat) does not match host (prod).\n- status: 401\n  message: Token not recognised.\n- status: 403\n  message: Token has been revoked.\n- status: 403\n  message: Token lacks the \"widget\" scope.\n"
source_yaml_url: https://artifacts.apis.io/dockflow-com/authentication/dockflow-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Shipping
- Logistics
- Container Tracking
- Freight Forwarding
- Supply Chain
---
