---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: launchspy-io-ads-api-openapi.yml
  format: yaml
  label: LaunchSpy Ads API
  slug: launchspy-io-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-ads-api-openapi.yml
- filename: launchspy-io-analysis-api-openapi.yml
  format: yaml
  label: LaunchSpy Analysis API
  slug: launchspy-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-analysis-api-openapi.yml
- filename: launchspy-io-creators-api-openapi.yml
  format: yaml
  label: LaunchSpy Creators API
  slug: launchspy-io-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-creators-api-openapi.yml
- filename: launchspy-io-funnels-api-openapi.yml
  format: yaml
  label: LaunchSpy Funnels API
  slug: launchspy-io-funnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-funnels-api-openapi.yml
- filename: launchspy-io-markets-api-openapi.yml
  format: yaml
  label: LaunchSpy Markets API
  slug: launchspy-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-markets-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: LaunchSpy Authentication
name_suffix: Authentication
oauth_flows: []
overview: LaunchSpy secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: LaunchSpy
provider_slug: launchspy-io
scheme_count: 3
schemes:
- description: API key created in Settings, API. Starts with lsk_.
  name: bearerKey
  scheme: bearer
  sources:
  - openapi/launchspy-io-openapi.yml
  type: http
- in: header
  name: headerKey
  parameter: X-API-Key
  sources:
  - openapi/launchspy-io-openapi.yml
  type: apiKey
- applies_to: https://launchspy.io/api/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://launchspy.io/api/mcp/oauth/authorize
      scopes:
        mcp:read: read-only MCP tools
      tokenUrl: https://launchspy.io/api/mcp/oauth/token
  name: mcpOAuth
  pkce: S256
  registration_endpoint: https://launchspy.io/api/mcp/oauth/register
  sources:
  - https://launchspy.io/.well-known/oauth-authorization-server
  - https://launchspy.io/docs/quickstart
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: launchspy-io-authentication
source_filename: launchspy-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://launchspy.io/docs/api\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  description: API key created in Settings, API. Starts with lsk_.\n  sources:\n  - openapi/launchspy-io-openapi.yml\n- name: headerKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/launchspy-io-openapi.yml\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://launchspy.io/api/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://launchspy.io/api/mcp/oauth/authorize\n      tokenUrl: https://launchspy.io/api/mcp/oauth/token\n      scopes:\n        mcp:read: read-only MCP tools\n  pkce: S256\n  registration_endpoint: https://launchspy.io/api/mcp/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  sources:\n  - https://launchspy.io/.well-known/oauth-authorization-server\n  - https://launchspy.io/docs/quickstart\n\
  docs: https://launchspy.io/docs/api\nkey_management:\n  prefix: lsk_\n  where: app.launchspy.io Settings -> API (https://app.launchspy.io/dashboard/settings?tab=api)\n  shown: once\n  revocable: true\n  headers:\n  - 'Authorization: Bearer lsk_...'\n  - 'X-API-Key: lsk_...'\n  source: https://launchspy.io/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/launchspy-io/authentication/launchspy-io-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Advertising
- Ad Intelligence
- Competitive Intelligence
- Marketing
- Creator Economy
- Funnels
- MCP
---
