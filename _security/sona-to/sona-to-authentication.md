---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sona-to-account-api-openapi.yml
  format: yaml
  label: sona.to Account API
  slug: sona-to-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-account-api-openapi.yml
- filename: sona-to-analytics-api-openapi.yml
  format: yaml
  label: sona.to Analytics API
  slug: sona-to-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-analytics-api-openapi.yml
- filename: sona-to-channels-api-openapi.yml
  format: yaml
  label: sona.to Channels API
  slug: sona-to-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-channels-api-openapi.yml
- filename: sona-to-files-api-openapi.yml
  format: yaml
  label: sona.to Files API
  slug: sona-to-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-files-api-openapi.yml
- filename: sona-to-posts-api-openapi.yml
  format: yaml
  label: sona.to Posts API
  slug: sona-to-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-posts-api-openapi.yml
- filename: sona-to-seo-api-openapi.yml
  format: yaml
  label: sona.to SEO API
  slug: sona-to-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-seo-api-openapi.yml
- filename: sona-to-webhooks-api-openapi.yml
  format: yaml
  label: sona.to Webhooks API
  slug: sona-to-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: sona.to Authentication
name_suffix: Authentication
oauth_flows: []
overview: sona.to secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: sona.to
provider_slug: sona-to
scheme_count: 1
schemes:
- description: 'Send your token as `Authorization: Bearer sona_...`.


    Tokens are shown once when created and stored hashed, so a lost token

    cannot be recovered. Revoke it and make another.'
  issued_from: Dashboard, under API
  name: bearerAuth
  scheme: bearer
  scopes:
  - read
  - write
  sources:
  - openapi/sona-to-openapi.yml
  tenancy: A token belongs to one team and can only ever reach that team's data.
  token_prefix: sona_
  type: http
slug: sona-to-authentication
source_filename: sona-to-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.sona.to/openapi.json
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developers.sona.to/openapi.json\ndocs: https://developers.sona.to/\nsources:\n- https://developers.sona.to/openapi.json\n- https://developers.sona.to/llms.txt\n- https://developers.sona.to/mcp\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: |-\n    Send your token as `Authorization: Bearer sona_...`.\n\n    Tokens are shown once when created and stored hashed, so a lost token\n    cannot be recovered. Revoke it and make another.\n  token_prefix: sona_\n  issued_from: Dashboard, under API\n  tenancy: A token belongs to one team and can only ever reach that team's data.\n  scopes: [read, write]\n  sources:\n  - openapi/sona-to-openapi.yml\nmcp:\n  endpoint: https://mcp.sona.to/mcp\n  methods:\n  - OAuth 2.1 with PKCE and dynamic client registration\n  - Authorization Bearer token header for clients without OAuth\nwebhook_signing:\n  header: Sona-Signature\n \
  \ format: t=<unix time>,v1=<hex HMAC SHA-256 of \"<t>.<raw body>\" keyed with the webhook signing secret>\n  replay_guard: Reject timestamps more than a few minutes old.\nerrors:\n- {status: 401, code: unauthenticated, meaning: no token was sent}\n- {status: 401, code: invalid_token, meaning: the token is unknown, revoked, expired, or its account is not active}\n- {status: 403, code: insufficient_scope, meaning: the token or the plan does not allow this action}\n"
source_yaml_url: https://artifacts.apis.io/sona-to/authentication/sona-to-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Social Media
- Social Media Management
- Scheduling
- SEO
- Rank Tracking
- AI Visibility
- Analytics
- MCP
- Webhook
---
