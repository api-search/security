---
anonymous_access: false
api_key_in: []
api_specs:
- filename: brandiz-io-business-api-openapi.yml
  format: yaml
  label: Brandiz.io Business API
  slug: brandiz-io-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-business-api-openapi.yml
- filename: brandiz-io-calendar-api-openapi.yml
  format: yaml
  label: Brandiz.io Calendar API
  slug: brandiz-io-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-calendar-api-openapi.yml
- filename: brandiz-io-channels-api-openapi.yml
  format: yaml
  label: Brandiz.io Channels API
  slug: brandiz-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-channels-api-openapi.yml
- filename: brandiz-io-ideas-api-openapi.yml
  format: yaml
  label: Brandiz.io Ideas API
  slug: brandiz-io-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-ideas-api-openapi.yml
- filename: brandiz-io-me-api-openapi.yml
  format: yaml
  label: Brandiz.io Me API
  slug: brandiz-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-me-api-openapi.yml
- filename: brandiz-io-media-api-openapi.yml
  format: yaml
  label: Brandiz.io Media API
  slug: brandiz-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-media-api-openapi.yml
- filename: brandiz-io-openapi-json-api-openapi.yml
  format: yaml
  label: Brandiz.io Openapi.json API
  slug: brandiz-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-openapi-json-api-openapi.yml
- filename: brandiz-io-package-api-openapi.yml
  format: yaml
  label: Brandiz.io Package API
  slug: brandiz-io-package-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-package-api-openapi.yml
- filename: brandiz-io-posts-api-openapi.yml
  format: yaml
  label: Brandiz.io Posts API
  slug: brandiz-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-posts-api-openapi.yml
- filename: brandiz-io-results-api-openapi.yml
  format: yaml
  label: Brandiz.io Results API
  slug: brandiz-io-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-results-api-openapi.yml
- filename: brandiz-io-settings-api-openapi.yml
  format: yaml
  label: Brandiz.io Settings API
  slug: brandiz-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-settings-api-openapi.yml
- filename: brandiz-io-working-api-openapi.yml
  format: yaml
  label: Brandiz.io Working API
  slug: brandiz-io-working-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandiz-io/openapi/brandiz-io-working-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Brandiz.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Brandiz.io declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Brandiz.io
provider_slug: brandiz-io
scheme_count: 2
schemes:
- description: 'API key made in Brandiz.io -> Connect AI -> Make an API key; shown once, only a fingerprint is stored. Sent as Authorization: Bearer.'
  key_prefix: bzapi_
  name: bearer
  permission_flag: Let it schedule and post for me (off by default) lets the key approve, disapprove and post without the owner's Approve.
  scheme: bearer
  type: http
- description: Used by the MCP connector sign-in; access tokens are also accepted by the REST API per the OpenAPI bearer scheme description.
  dynamic_registration: https://www.brandiz.io/api/mcp/register
  flows:
    authorizationCode:
      authorizationUrl: https://www.brandiz.io/connect/authorize
      refreshUrl: https://www.brandiz.io/api/mcp/token
      scopes:
        studio: The Brandiz.io studio
      tokenUrl: https://www.brandiz.io/api/mcp/token
  name: oauth2
  pkce: S256
  type: oauth2
slug: brandiz-io-authentication
source_filename: brandiz-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Brandiz.io studio authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.brandiz.io/developers\n- https://www.brandiz.io/agents\n- https://www.brandiz.io/.well-known/oauth-authorization-server\ndocs: https://www.brandiz.io/developers\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  key_prefix: bzapi_\n  description: 'API key made in Brandiz.io -> Connect AI -> Make an API key; shown once, only a fingerprint is stored. Sent as Authorization: Bearer.'\n  permission_flag: Let it schedule and post for me (off by default) lets the key approve, disapprove and post without the owner's Approve.\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://www.brandiz.io/connect/authorize\n      tokenUrl: https://www.brandiz.io/api/mcp/token\n      refreshUrl: https://www.brandiz.io/api/mcp/token\n      scopes:\n        studio: The Brandiz.io studio\n  pkce: S256\n  dynamic_registration: https://www.brandiz.io/api/mcp/register\n\
  \  description: Used by the MCP connector sign-in; access tokens are also accepted by the REST API per the OpenAPI bearer scheme description.\n"
source_yaml_url: https://artifacts.apis.io/brandiz-io/authentication/brandiz-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Social Media
- Content Creation
- Marketing
- Artificial Intelligence
- Scheduling
- MCP
- Agents
---
