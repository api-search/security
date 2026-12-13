---
anonymous_access: false
api_key_in: []
api_specs:
- filename: seenpaid-com-accounts-api-openapi.yml
  format: yaml
  label: Seenpaid Accounts API
  slug: seenpaid-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-accounts-api-openapi.yml
- filename: seenpaid-com-analytics-api-openapi.yml
  format: yaml
  label: Seenpaid Analytics API
  slug: seenpaid-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-analytics-api-openapi.yml
- filename: seenpaid-com-api-keys-api-openapi.yml
  format: yaml
  label: Seenpaid Api Keys API
  slug: seenpaid-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-api-keys-api-openapi.yml
- filename: seenpaid-com-autopilot-api-openapi.yml
  format: yaml
  label: Seenpaid Autopilot API
  slug: seenpaid-com-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-autopilot-api-openapi.yml
- filename: seenpaid-com-billing-api-openapi.yml
  format: yaml
  label: Seenpaid Billing API
  slug: seenpaid-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-billing-api-openapi.yml
- filename: seenpaid-com-bio-api-openapi.yml
  format: yaml
  label: Seenpaid Bio API
  slug: seenpaid-com-bio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-bio-api-openapi.yml
- filename: seenpaid-com-experiments-api-openapi.yml
  format: yaml
  label: Seenpaid Experiments API
  slug: seenpaid-com-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-experiments-api-openapi.yml
- filename: seenpaid-com-health-api-openapi.yml
  format: yaml
  label: Seenpaid Health API
  slug: seenpaid-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-health-api-openapi.yml
- filename: seenpaid-com-insights-api-openapi.yml
  format: yaml
  label: Seenpaid Insights API
  slug: seenpaid-com-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-insights-api-openapi.yml
- filename: seenpaid-com-media-api-openapi.yml
  format: yaml
  label: Seenpaid Media API
  slug: seenpaid-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-media-api-openapi.yml
- filename: seenpaid-com-notifications-api-openapi.yml
  format: yaml
  label: Seenpaid Notifications API
  slug: seenpaid-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-notifications-api-openapi.yml
- filename: seenpaid-com-posts-api-openapi.yml
  format: yaml
  label: Seenpaid Posts API
  slug: seenpaid-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-posts-api-openapi.yml
- filename: seenpaid-com-proof-api-openapi.yml
  format: yaml
  label: Seenpaid Proof API
  slug: seenpaid-com-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-proof-api-openapi.yml
- filename: seenpaid-com-recycle-api-openapi.yml
  format: yaml
  label: Seenpaid Recycle API
  slug: seenpaid-com-recycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-recycle-api-openapi.yml
- filename: seenpaid-com-referrals-api-openapi.yml
  format: yaml
  label: Seenpaid Referrals API
  slug: seenpaid-com-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-referrals-api-openapi.yml
- filename: seenpaid-com-revenue-api-openapi.yml
  format: yaml
  label: Seenpaid Revenue API
  slug: seenpaid-com-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-revenue-api-openapi.yml
- filename: seenpaid-com-revenue-connectors-api-openapi.yml
  format: yaml
  label: Seenpaid Revenue Connectors API
  slug: seenpaid-com-revenue-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-revenue-connectors-api-openapi.yml
- filename: seenpaid-com-stats-api-openapi.yml
  format: yaml
  label: Seenpaid Stats API
  slug: seenpaid-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-stats-api-openapi.yml
- filename: seenpaid-com-stripe-connect-api-openapi.yml
  format: yaml
  label: Seenpaid Stripe Connect API
  slug: seenpaid-com-stripe-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-stripe-connect-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Seenpaid Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Seenpaid secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Seenpaid
provider_slug: seenpaid-com
scheme_count: 2
schemes:
- bearerFormat: sp_...
  description: 'A per-org API key generated in Settings → API (dashboard) or POST /api/api-keys. Send as `Authorization: Bearer sp_...`. Shown in full only once, at creation.'
  name: ApiKeyAuth
  scheme: bearer
  sources:
  - openapi/openapi.json
  - openapi/seenpaid-com-openapi.json
  type: http
- description: 'OAuth 2.1 authorization-code flow with PKCE, for clients that can''t send a static bearer header (e.g. the claude.ai web MCP connector). Consent happens in the seenpaid dashboard; the minted access token (`spa_...`) resolves to the same org context as an API key. Discovery: GET /.well-known/oauth-protected-resource (RFC 9728) and GET /.well-known/oauth-authorization-server.'
  flows:
  - authorizationUrl: https://api.seenpaid.com/authorize
    flow: authorizationCode
    scopes: 9
    tokenUrl: https://api.seenpaid.com/token
  name: OAuth2
  sources:
  - openapi/openapi.json
  - openapi/seenpaid-com-openapi.json
  type: oauth2
slug: seenpaid-com-authentication
source_filename: seenpaid-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/openapi.json, openapi/seenpaid-com-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: ApiKeyAuth\n  type: http\n  scheme: bearer\n  bearerFormat: sp_...\n  description: 'A per-org API key generated in Settings → API (dashboard) or POST /api/api-keys.\n    Send as `Authorization: Bearer sp_...`. Shown in full only once, at creation.'\n  sources:\n  - openapi/openapi.json\n  - openapi/seenpaid-com-openapi.json\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.seenpaid.com/authorize\n    tokenUrl: https://api.seenpaid.com/token\n    scopes: 9\n  description: 'OAuth 2.1 authorization-code flow with PKCE, for clients that can''t send a\n    static bearer header (e.g. the claude.ai web MCP connector). Consent happens in the seenpaid\n    dashboard; the minted access token (`spa_...`) resolves to the same org\
  \ context as an API\n    key. Discovery: GET /.well-known/oauth-protected-resource (RFC 9728) and GET /.well-known/oauth-authorization-server.'\n  sources:\n  - openapi/openapi.json\n  - openapi/seenpaid-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/seenpaid-com/authentication/seenpaid-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Social Media
- Scheduler
- AI Integration
- Marketing
- Automation
---
