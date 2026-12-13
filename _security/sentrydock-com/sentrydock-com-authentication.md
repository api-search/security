---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sentrydock-com-account-api-openapi.yml
  format: yaml
  label: SentryDock Account API
  slug: sentrydock-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-account-api-openapi.yml
- filename: sentrydock-com-alerts-api-openapi.yml
  format: yaml
  label: SentryDock Alerts API
  slug: sentrydock-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-alerts-api-openapi.yml
- filename: sentrydock-com-api-docs-md-api-openapi.yml
  format: yaml
  label: SentryDock Api Docs.md API
  slug: sentrydock-com-api-docs-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-api-docs-md-api-openapi.yml
- filename: sentrydock-com-delivery-api-openapi.yml
  format: yaml
  label: SentryDock Delivery API
  slug: sentrydock-com-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-delivery-api-openapi.yml
- filename: sentrydock-com-mcp-api-openapi.yml
  format: yaml
  label: SentryDock MCP API
  slug: sentrydock-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-mcp-api-openapi.yml
- filename: sentrydock-com-monitors-api-openapi.yml
  format: yaml
  label: SentryDock Monitors API
  slug: sentrydock-com-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-monitors-api-openapi.yml
- filename: sentrydock-com-news-api-openapi.yml
  format: yaml
  label: SentryDock News API
  slug: sentrydock-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-news-api-openapi.yml
- filename: sentrydock-com-usage-api-openapi.yml
  format: yaml
  label: SentryDock Usage API
  slug: sentrydock-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-usage-api-openapi.yml
- filename: sentrydock-com-well-known-api-openapi.yml
  format: yaml
  label: SentryDock .well Known API
  slug: sentrydock-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-well-known-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: SentryDock Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: SentryDock secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: SentryDock
provider_slug: sentrydock-com
scheme_count: 2
schemes:
- bearerFormat: sd_live_ / sd_test_
  description: API key from Settings → Agents.
  name: agentKey
  scheme: bearer
  sources:
  - openapi/sentrydock-com-openapi.json
  type: http
- flows:
  - authorizationUrl: https://ijreawnnhfsewublnhlc.supabase.co/auth/v1/oauth/authorize
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://ijreawnnhfsewublnhlc.supabase.co/auth/v1/oauth/token
  name: agentOAuth
  sources:
  - openapi/sentrydock-com-openapi.json
  type: oauth2
slug: sentrydock-com-authentication
source_filename: sentrydock-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/sentrydock-com-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: agentKey\n  type: http\n  scheme: bearer\n  bearerFormat: sd_live_ / sd_test_\n  description: API key from Settings → Agents.\n  sources:\n  - openapi/sentrydock-com-openapi.json\n- name: agentOAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://ijreawnnhfsewublnhlc.supabase.co/auth/v1/oauth/authorize\n    tokenUrl: https://ijreawnnhfsewublnhlc.supabase.co/auth/v1/oauth/token\n    scopes: 4\n  sources:\n  - openapi/sentrydock-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sentrydock-com/authentication/sentrydock-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Monitoring
- Alerts
- News
- Multilingual
---
