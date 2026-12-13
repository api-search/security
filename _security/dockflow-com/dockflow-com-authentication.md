---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dockflow-com-v3document-api-openapi.yml
  format: yaml
  label: Dockflow Documents API
  slug: dockflow-com-v3document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-v3document-api-openapi.yml
- filename: dockflow-com-v3downstream-api-openapi.yml
  format: yaml
  label: Dockflow Tradeflows API
  slug: dockflow-com-v3downstream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-v3downstream-api-openapi.yml
- filename: dockflow-com-v3upstream-api-openapi.yml
  format: yaml
  label: Dockflow Upstream API
  slug: dockflow-com-v3upstream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-v3upstream-api-openapi.yml
- filename: dockflow-com-widgetsearch-api-openapi.yml
  format: yaml
  label: Dockflow Widget API
  slug: dockflow-com-widgetsearch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-widgetsearch-api-openapi.yml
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
source_yaml: "generated: '2026-12-07'\nmethod: searched\nsource: https://api.dockflow.com/v3/openapi.json; https://docs.dockflow.com/llms-full.txt\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  description: An API key, `{env}_{entity-slug}_{secret}`.\n  sources:\n  - openapi/dockflow-com-v3document-api-openapi.yml\n  - openapi/dockflow-com-v3downstream-api-openapi.yml\n  - openapi/dockflow-com-v3upstream-api-openapi.yml\n  - openapi/dockflow-com-widgetsearch-api-openapi.yml\ndocs: https://docs.dockflow.com/api-reference/\nkey_management:\n  console: https://console.dockflow.com\n  self_serve: true\n  environments:\n  - Production\n  - UAT\n  scopes:\n  - downstream\n  - upstream\n  - widget\n  note: Keys are created in the API Console (API Keys) per environment and per scope;\n    a widget key cannot combine with other scopes and is exposed in page source.\nmcp:\n  endpoint: https://mcp.dockflow.com/mcp\n  type: oauth2\n  authorization_server:\
  \ https://mcp.dockflow.com\n  scopes_supported:\n  - read\n  - write\n  - claudeai\n  evidence: https://mcp.dockflow.com/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/dockflow-com/authentication/dockflow-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Shipping
- Logistics
- Container Tracking
- Freight Forwarding
- Supply Chain
---
