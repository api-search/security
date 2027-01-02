---
anonymous_access: false
api_key_in: []
api_specs:
- filename: acleddata-com-openapi-generated.yml
  format: yaml
  label: ACLED API
  slug: acled-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acleddata-com/openapi/_ae-authored/acleddata-com-openapi-generated.yml
auth_types:
- oauth2
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ACLED Authentication
name_suffix: Authentication
oauth_flows: []
overview: ACLED secures its APIs with oauth2 and apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ACLED
provider_slug: acleddata-com
scheme_count: 2
schemes:
- client_id: acled
  docs: https://acleddata.com/api-documentation/getting-started
  flow: password
  header: 'Authorization: Bearer {token}'
  name: oauth2-password
  refreshUrl: https://acleddata.com/oauth/token
  scopes:
  - authenticated
  tokenUrl: https://acleddata.com/oauth/token
  token_lifetime: access token valid for 24 hours and a refresh token valid for 14 days
  type: oauth2
- description: Cookie-based authentication after logging in at https://acleddata.com or via the documented login request; intended for browser or tool-based access (e.g. Postman).
  docs: https://acleddata.com/api-documentation/getting-started
  in: cookie
  name: session-cookie
  type: apiKey
slug: acleddata-com-authentication
source_filename: acleddata-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://acleddata.com/api-documentation/getting-started\ndocs: https://acleddata.com/api-documentation/getting-started\nsummary: Access requires a myACLED account. Programmatic access uses an OAuth 2.0 resource-owner password grant against https://acleddata.com/oauth/token (client_id \"acled\", scope \"authenticated\"), returning a Bearer access token valid 24 hours and a refresh token valid 14 days. Browser and tool access can instead use a Drupal session cookie obtained by logging in.\nschemes:\n- name: oauth2-password\n  type: oauth2\n  flow: password\n  tokenUrl: https://acleddata.com/oauth/token\n  refreshUrl: https://acleddata.com/oauth/token\n  client_id: acled\n  scopes:\n  - authenticated\n  token_lifetime: access token valid for 24 hours and a refresh token valid for 14 days\n  header: 'Authorization: Bearer {token}'\n  docs: https://acleddata.com/api-documentation/getting-started\n- name: session-cookie\n  type:\
  \ apiKey\n  in: cookie\n  description: Cookie-based authentication after logging in at https://acleddata.com or via the documented login request; intended for browser or tool-based access (e.g. Postman).\n  docs: https://acleddata.com/api-documentation/getting-started\n"
source_yaml_url: https://artifacts.apis.io/acleddata-com/authentication/acleddata-com-authentication.yml
summary_line: oauth2/apiKey · 2 schemes
tags:
- Conflict Data
- Political Violence
- Open Data
- Geopolitical Risk
- Research
- Humanitarian
- Data API
---
