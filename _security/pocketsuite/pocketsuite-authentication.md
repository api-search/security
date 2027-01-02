---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PocketSuite Authentication
name_suffix: Authentication
oauth_flows: []
overview: PocketSuite declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PocketSuite
provider_slug: pocketsuite
scheme_count: 1
schemes:
- authorizationUrl: https://api.pocketsuite.io/gateway/oauth/authorize
  flow: authorizationCode
  header: 'Authorization: Bearer {access_token}'
  name: oauth2
  note: Documented as used through the Zapier integration ("Users authorize the Zapier integration via OAuth, and Zapier manages token refresh automatically"). No public client registration path for other integrators is documented.
  refreshUrl: https://api.pocketsuite.io/gateway/oauth/token
  scopes:
  - read:bookings
  - read:payments
  - read:clients
  - write:clients
  - read:subaccounts
  tokenUrl: https://api.pocketsuite.io/gateway/oauth/token
  token_type: Bearer
  type: oauth2
slug: pocketsuite-authentication
source_filename: pocketsuite-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://support.pocketsuite.io/hc/en-us/articles/41955941230605-Zapier-API-Documentation\ndocs: https://support.pocketsuite.io/hc/en-us/articles/41955941230605-Zapier-API-Documentation\nsummary: PocketSuite's gateway API (used by its Zapier integration) is secured with OAuth 2.0 Authorization Code Grant; requests carry a Bearer access token, and Zapier manages token refresh.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  authorizationUrl: https://api.pocketsuite.io/gateway/oauth/authorize\n  tokenUrl: https://api.pocketsuite.io/gateway/oauth/token\n  refreshUrl: https://api.pocketsuite.io/gateway/oauth/token\n  token_type: Bearer\n  header: 'Authorization: Bearer {access_token}'\n  scopes: [read:bookings, read:payments, read:clients, write:clients, read:subaccounts]\n  note: Documented as used through the Zapier integration (\"Users authorize the Zapier integration via OAuth, and Zapier manages token\
  \ refresh automatically\"). No public client registration path for other integrators is documented.\n"
source_yaml_url: https://artifacts.apis.io/pocketsuite/authentication/pocketsuite-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Scheduling
- Booking
- Payments
- Small Business
- CRM
- Zapier
- Webhook
- OAuth
---
