---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Dayra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dayra declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Dayra
provider_slug: dayra
scheme_count: 2
schemes:
- credential_delivery: email (encrypted), issued by the Dayra team; no self-serve signup
  description: Dayra emails partners an encrypted client_id and client_secret; the partner POSTs them in the request body to /v1/partners/oauth/token to obtain a "machine-to-machine token" (token_type Bearer, expires_in 604800 seconds in the documented example). Testing and Live credentials are issued separately; Live credentials only after the go-live review.
  flow: clientCredentials
  name: partnerClientCredentials
  scopes: []
  tokenUrl: https://<base-url>/v1/partners/oauth/token
  token_lifetime_seconds_example: 604800
  type: oauth2
- description: Every documented endpoint lists an Authorization header "Bearer <machine-to-machine-token>".
  format: Bearer <machine-to-machine-token>
  header: Authorization
  in: header
  name: bearerToken
  scheme: bearer
  type: http
slug: dayra-authentication
source_filename: dayra-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.dayra.co/api-docs/getting-started/integration\ndocs: https://docs.dayra.co/api-docs/getting-started/integration\nschemes:\n- name: partnerClientCredentials\n  type: oauth2\n  flow: clientCredentials\n  tokenUrl: https://<base-url>/v1/partners/oauth/token\n  description: Dayra emails partners an encrypted client_id and client_secret; the partner POSTs them in the\n    request body to /v1/partners/oauth/token to obtain a \"machine-to-machine token\" (token_type Bearer,\n    expires_in 604800 seconds in the documented example). Testing and Live credentials are issued separately;\n    Live credentials only after the go-live review.\n  credential_delivery: email (encrypted), issued by the Dayra team; no self-serve signup\n  token_lifetime_seconds_example: 604800\n  scopes: []\n- name: bearerToken\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer <machine-to-machine-token>\n  description:\
  \ Every documented endpoint lists an Authorization header \"Bearer <machine-to-machine-token>\".\nenvironments:\n- name: Testing\n  base_url: https://api.testdayra.com\n- name: Live\n  base_url: https://api.dayra.co\nnote: Read from the docs only; the token endpoint was not called (probe-safety rule). No OAuth scopes are documented.\n"
source_yaml_url: https://artifacts.apis.io/dayra/authentication/dayra-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Fintech
- Microfinance
- Embedded Finance
- Lending
- Buy Now Pay Later
- Earned Wage Access
- Egypt
---
