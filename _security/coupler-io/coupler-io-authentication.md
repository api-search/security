---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: coupler-io-actions-api-openapi.yml
  format: yaml
  label: Coupler.io Actions API
  slug: coupler-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-actions-api-openapi.yml
- filename: coupler-io-agent-skills-api-openapi.yml
  format: yaml
  label: Coupler.io Agent Skills API
  slug: coupler-io-agent-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-agent-skills-api-openapi.yml
- filename: coupler-io-credentials-api-openapi.yml
  format: yaml
  label: Coupler.io Credentials API
  slug: coupler-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-credentials-api-openapi.yml
- filename: coupler-io-custom-dashboards-api-openapi.yml
  format: yaml
  label: Coupler.io Custom Dashboards API
  slug: coupler-io-custom-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-custom-dashboards-api-openapi.yml
- filename: coupler-io-dataflows-api-openapi.yml
  format: yaml
  label: Coupler.io Dataflows API
  slug: coupler-io-dataflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-dataflows-api-openapi.yml
- filename: coupler-io-datasets-api-openapi.yml
  format: yaml
  label: Coupler.io Datasets API
  slug: coupler-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-datasets-api-openapi.yml
- filename: coupler-io-integrations-api-openapi.yml
  format: yaml
  label: Coupler.io Integrations API
  slug: coupler-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-integrations-api-openapi.yml
- filename: coupler-io-templates-api-openapi.yml
  format: yaml
  label: Coupler.io Templates API
  slug: coupler-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-templates-api-openapi.yml
- filename: coupler-io-workspaces-api-openapi.yml
  format: yaml
  label: Coupler.io Workspaces API
  slug: coupler-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-workspaces-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Coupler.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Coupler.io secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Coupler.io
provider_slug: coupler-io
scheme_count: 2
schemes:
- description: 'Bearer token: a personal API token or an OAuth access token.'
  format: Bearer <token>
  in: header
  name: BearerAuth
  notes:
  - A value with no scheme is accepted and treated as a bearer token. Any other scheme is left unchanged and will not authenticate.
  - The token is a personal API token from the API page in Settings (https://app.coupler.io/app/api). The personal token does not expire. Regenerating it on that page replaces the previous token.
  - The organization must be on a plan that includes the public API. Otherwise the API returns 403.
  parameter: Authorization
  sources:
  - openapi/coupler-io-openapi.yml
  - https://docs.coupler.io/api/authentication
  type: apiKey
- flows:
    authorizationCode:
      scopes:
        mcp: Access the Coupler.io remote MCP server
      tokenUrl: https://auth.coupler.io/oauth2/token
  name: MCP OAuth
  registration_endpoint: https://auth.coupler.io/oauth2/register
  sources:
  - https://mcp.coupler.io/.well-known/oauth-authorization-server
  - https://mcp.coupler.io/.well-known/oauth-protected-resource/mcp
  surface: https://mcp.coupler.io/mcp
  type: oauth2
slug: coupler-io-authentication
source_filename: coupler-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.coupler.io/api/authentication\n- openapi/coupler-io-openapi.yml\ndocs: https://docs.coupler.io/api/authentication\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: BearerAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: Bearer <token>\n  description: 'Bearer token: a personal API token or an OAuth access token.'\n  notes:\n  - A value with no scheme is accepted and treated as a bearer token. Any other scheme is left unchanged and will not authenticate.\n  - The token is a personal API token from the API page in Settings (https://app.coupler.io/app/api). The personal token does not expire. Regenerating it on that page replaces the previous token.\n  - The organization must be on a plan that includes the public API. Otherwise the API returns 403.\n  sources:\n  - openapi/coupler-io-openapi.yml\n  - https://docs.coupler.io/api/authentication\n- name:\
  \ MCP OAuth\n  type: oauth2\n  surface: https://mcp.coupler.io/mcp\n  flows:\n    authorizationCode:\n      tokenUrl: https://auth.coupler.io/oauth2/token\n      scopes:\n        mcp: Access the Coupler.io remote MCP server\n  registration_endpoint: https://auth.coupler.io/oauth2/register\n  sources:\n  - https://mcp.coupler.io/.well-known/oauth-authorization-server\n  - https://mcp.coupler.io/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/coupler-io/authentication/coupler-io-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- Data Integration
- ETL
- Analytics
- Business Intelligence
- Reporting
- Dashboards
- MCP
- AI Agents
- No-Code
---
