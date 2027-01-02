---
anonymous_access: false
api_key_in: []
api_specs:
- filename: thinksurance-notification-api-openapi.yml
  format: yaml
  label: Thinksurance Notification API
  slug: thinksurance-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinksurance/openapi/thinksurance-notification-api-openapi.yml
- filename: thinksurance-openviva-api-openapi.yml
  format: yaml
  label: Thinksurance Open VIVA API
  slug: thinksurance-openviva-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinksurance/openapi/thinksurance-openviva-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Thinksurance Authentication
name_suffix: Authentication
oauth_flows: []
overview: Thinksurance declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Thinksurance
provider_slug: thinksurance
scheme_count: 3
schemes:
- api: thinksurance:notification-api
  credentials: accessKey and secretKey, issued by the Thinksurance Support Team
  docs_quote: The access token has a limited validity period of 4 hours .
  name: notification-api-v2-access-token
  renewal: On the first response indicating an invalid request, obtain a new token.
  scheme: bearer
  source: https://thinksurance.atlassian.net/wiki/spaces/TSWIKI/pages/3323854849
  token_endpoint: /api/auth/v2/token
  token_endpoint_note: The V2 Authentication page names the path both as /api/auth/v2/token (prose) and /api/auth/v2/tokens (action table).
  token_lifetime: 4 hours (response field expires_in, seconds)
  type: http
- api: thinksurance:forward-api
  credentials: hash and secret, issued by the Thinksurance Support Team
  docs_quote: The security token has a limited validity period of 15 minutes .
  header: 'Authorization: Bearer {{token}}'
  name: forward-api-security-token
  scheme: bearer
  source: https://thinksurance.atlassian.net/wiki/spaces/TSWIKI/pages/3244195860
  token_endpoint: https://ipn.thinksurance.de/api/ipn/tokens
  token_lifetime: 15 minutes (response field expired, MySQL datetime)
  type: http
- api: thinksurance:forward-api
  description: Per-request broker or account identifier sent alongside the bearer token; the broker b-token is shown in the Advisory Suite profile settings ("b-token (benötigt für MVP-Schnittstelle)").
  headers:
  - X-Broker-Token
  - X-Account-Token
  in: header
  name: forward-api-context-headers
  source: https://thinksurance.atlassian.net/wiki/spaces/TSWIKI/pages/3281747969
  type: apiKey
slug: thinksurance-authentication
source_filename: thinksurance-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://thinksurance.atlassian.net/wiki/spaces/TSWIKI/pages/3323854849\ndocs: https://thinksurance.atlassian.net/wiki/spaces/TSWIKI/pages/3323854849\nnote: The published Notification API V2 Swagger declares no securitySchemes; the auth profile below is read from the provider's Confluence docs. The token endpoints were not called (documentation read only).\nschemes:\n- name: notification-api-v2-access-token\n  type: http\n  scheme: bearer\n  api: thinksurance:notification-api\n  token_endpoint: /api/auth/v2/token\n  token_endpoint_note: The V2 Authentication page names the path both as /api/auth/v2/token (prose) and /api/auth/v2/tokens (action table).\n  credentials: accessKey and secretKey, issued by the Thinksurance Support Team\n  token_lifetime: 4 hours (response field expires_in, seconds)\n  docs_quote: The access token has a limited validity period of 4 hours .\n  renewal: On the first response indicating an invalid request,\
  \ obtain a new token.\n  source: https://thinksurance.atlassian.net/wiki/spaces/TSWIKI/pages/3323854849\n- name: forward-api-security-token\n  type: http\n  scheme: bearer\n  api: thinksurance:forward-api\n  header: 'Authorization: Bearer {{token}}'\n  token_endpoint: https://ipn.thinksurance.de/api/ipn/tokens\n  credentials: hash and secret, issued by the Thinksurance Support Team\n  token_lifetime: 15 minutes (response field expired, MySQL datetime)\n  docs_quote: The security token has a limited validity period of 15 minutes .\n  source: https://thinksurance.atlassian.net/wiki/spaces/TSWIKI/pages/3244195860\n- name: forward-api-context-headers\n  type: apiKey\n  in: header\n  api: thinksurance:forward-api\n  headers: [X-Broker-Token, X-Account-Token]\n  description: Per-request broker or account identifier sent alongside the bearer token; the broker b-token is shown in the Advisory Suite profile settings (\"b-token (benötigt für MVP-Schnittstelle)\").\n  source: https://thinksurance.atlassian.net/wiki/spaces/TSWIKI/pages/3281747969\n"
source_yaml_url: https://artifacts.apis.io/thinksurance/authentication/thinksurance-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Insurance
- Insurtech
- Commercial Insurance
- Industrial Insurance
- Insurance Brokers
- Germany
---
