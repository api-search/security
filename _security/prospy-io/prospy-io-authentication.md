---
anonymous_access: false
api_key_in: []
api_specs:
- filename: prospy-io-alerts-api-openapi.yml
  format: yaml
  label: Prospy Alerts API
  slug: prospy-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-alerts-api-openapi.yml
- filename: prospy-io-categories-api-openapi.yml
  format: yaml
  label: Prospy Categories API
  slug: prospy-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-categories-api-openapi.yml
- filename: prospy-io-keyword-groups-api-openapi.yml
  format: yaml
  label: Prospy Keyword Groups API
  slug: prospy-io-keyword-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-keyword-groups-api-openapi.yml
- filename: prospy-io-keywords-api-openapi.yml
  format: yaml
  label: Prospy Keywords API
  slug: prospy-io-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-keywords-api-openapi.yml
- filename: prospy-io-me-api-openapi.yml
  format: yaml
  label: Prospy Me API
  slug: prospy-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-me-api-openapi.yml
- filename: prospy-io-mentions-api-openapi.yml
  format: yaml
  label: Prospy Mentions API
  slug: prospy-io-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-mentions-api-openapi.yml
- filename: prospy-io-projects-api-openapi.yml
  format: yaml
  label: Prospy Projects API
  slug: prospy-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-projects-api-openapi.yml
- filename: prospy-io-saved-views-api-openapi.yml
  format: yaml
  label: Prospy Saved Views API
  slug: prospy-io-saved-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-saved-views-api-openapi.yml
- filename: prospy-io-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Prospy Webhook Deliveries API
  slug: prospy-io-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-webhook-deliveries-api-openapi.yml
- filename: prospy-io-webhooks-api-openapi.yml
  format: yaml
  label: Prospy Webhooks API
  slug: prospy-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Prospy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prospy secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Prospy
provider_slug: prospy-io
scheme_count: 2
schemes:
- bearerFormat: psy_live_<32 base62 characters>
  key_prefix: psy_live_
  name: bearerAuth
  note: Create a key in Integrations -> API & MCP; shown once. Read keys allow GET; full keys allow writes within the project role. Active subscription required.
  scheme: bearer
  sources:
  - openapi/prospy-io-openapi.yml
  - https://prospy.io/docs/api.md
  type: http
- applies_to: https://prospy.io/api/mcp
  dynamic_client_registration: https://prospy.io/api/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://prospy.io/api/oauth/authorize
      refreshUrl: https://prospy.io/api/oauth/token
      scopes:
        prospy:read: read
        prospy:write: write
      tokenUrl: https://prospy.io/api/oauth/token
  name: oauth2-mcp
  pkce: S256
  revocation: https://prospy.io/api/oauth/revoke
  sources:
  - https://prospy.io/.well-known/oauth-authorization-server
  - https://prospy.io/docs/mcp.md
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: prospy-io-authentication
source_filename: prospy-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/prospy-io-openapi.yml\n- https://prospy.io/docs/api.md\n- https://prospy.io/docs/mcp.md\n- https://prospy.io/.well-known/oauth-authorization-server\ndocs: https://prospy.io/docs/api\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: psy_live_<32 base62 characters>\n  key_prefix: psy_live_\n  note: Create a key in Integrations -> API & MCP; shown once. Read keys allow GET; full keys allow writes within the project role. Active subscription required.\n  sources:\n  - openapi/prospy-io-openapi.yml\n  - https://prospy.io/docs/api.md\n- name: oauth2-mcp\n  type: oauth2\n  applies_to: https://prospy.io/api/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://prospy.io/api/oauth/authorize\n      tokenUrl: https://prospy.io/api/oauth/token\n      refreshUrl: https://prospy.io/api/oauth/token\n      scopes:\n        prospy:read: read\n\
  \        prospy:write: write\n  pkce: S256\n  dynamic_client_registration: https://prospy.io/api/oauth/register\n  revocation: https://prospy.io/api/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  sources:\n  - https://prospy.io/.well-known/oauth-authorization-server\n  - https://prospy.io/docs/mcp.md\n"
source_yaml_url: https://artifacts.apis.io/prospy-io/authentication/prospy-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Social Listening
- Lead Generation
- Brand Monitoring
- AI Search Visibility
- Reddit
- MCP
- Webhook
- Marketing
---
