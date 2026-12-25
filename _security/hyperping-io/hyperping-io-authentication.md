---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hyperping-io-incidents-api-openapi.yml
  format: yaml
  label: Hyperping Incidents API
  slug: hyperping-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-incidents-api-openapi.yml
- filename: hyperping-io-maintenance-api-openapi.yml
  format: yaml
  label: Hyperping Maintenance API
  slug: hyperping-io-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-maintenance-api-openapi.yml
- filename: hyperping-io-monitor-groups-api-openapi.yml
  format: yaml
  label: Hyperping Monitor groups API
  slug: hyperping-io-monitor-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-monitor-groups-api-openapi.yml
- filename: hyperping-io-monitors-api-openapi.yml
  format: yaml
  label: Hyperping Monitors API
  slug: hyperping-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-monitors-api-openapi.yml
- filename: hyperping-io-outages-api-openapi.yml
  format: yaml
  label: Hyperping Outages API
  slug: hyperping-io-outages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-outages-api-openapi.yml
- filename: hyperping-io-reports-api-openapi.yml
  format: yaml
  label: Hyperping Reports API
  slug: hyperping-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-reports-api-openapi.yml
- filename: hyperping-io-sso-connections-api-openapi.yml
  format: yaml
  label: Hyperping SSO connections API
  slug: hyperping-io-sso-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-sso-connections-api-openapi.yml
- filename: hyperping-io-status-pages-api-openapi.yml
  format: yaml
  label: Hyperping Status pages API
  slug: hyperping-io-status-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-status-pages-api-openapi.yml
- filename: hyperping-io-health-checks-api-openapi.yml
  format: yaml
  label: Hyperping Health Checks API
  slug: hyperping-io-health-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-health-checks-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Hyperping Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hyperping declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Hyperping
provider_slug: hyperping-io
scheme_count: 2
schemes:
- description: Project API key created in the dashboard Developers tab (app.hyperping.io/project/developers). Shown once at creation; optional expiration date.
  format: 'Authorization: Bearer YOUR_API_KEY'
  header: Authorization
  in: header
  key_prefix_example: sk_
  name: bearerAuth
  permissions:
  - description: Full access to all API endpoints. Can create, read, update, and delete resources.
    name: Read & Write
  - description: Can only read data from GET endpoints. Cannot create, update, or delete resources.
    name: Read-only
  scheme: bearer
  scope: per-project (the API key determines the project)
  type: http
- applies_to: Hosted MCP server (api.hyperping.io/v1/mcp, api.eu.hyperping.io/v1/mcp) and the CLI
  description: OAuth 2.1 for interactive clients or a project API key in the Authorization Bearer header for automation (llms.txt). The user selects one project and Read only or read-write access.
  name: mcp-oauth
  source: https://hyperping.com/llms.txt
  type: oauth2
slug: hyperping-io-authentication
source_filename: hyperping-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://hyperping.com/docs/api/authentication\ndocs: https://hyperping.com/docs/api/authentication\nname: Hyperping authentication\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_API_KEY'\n  key_prefix_example: sk_\n  description: Project API key created in the dashboard Developers tab (app.hyperping.io/project/developers). Shown once at creation; optional expiration date.\n  permissions:\n  - name: Read & Write\n    description: Full access to all API endpoints. Can create, read, update, and delete resources.\n  - name: Read-only\n    description: Can only read data from GET endpoints. Cannot create, update, or delete resources.\n  scope: per-project (the API key determines the project)\n- name: mcp-oauth\n  type: oauth2\n  applies_to: Hosted MCP server (api.hyperping.io/v1/mcp, api.eu.hyperping.io/v1/mcp) and the CLI\n  description:\
  \ \"OAuth 2.1 for interactive clients or a project API key in the Authorization Bearer header for automation (llms.txt). The user selects one project and Read only or read-write access.\"\n  source: https://hyperping.com/llms.txt\nnotes:\n- A Read-only key on a write endpoint returns 403 (https://hyperping.com/docs/api/errors).\n- Webhooks V2 API calls also send a `projectuuid` header (https://hyperping.com/docs/api/webhooks-v2).\n"
source_yaml_url: https://artifacts.apis.io/hyperping-io/authentication/hyperping-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Uptime Monitoring
- Status Pages
- Incident Management
- On-Call
- API Monitoring
- Observability
- MCP
---
