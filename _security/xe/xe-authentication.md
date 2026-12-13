---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xe-currency-data-openapi.yml
  format: yaml
  label: Xe Currency Data API
  slug: currency-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xe/openapi/xe-currency-data-openapi.yml
- filename: xe-payments-openapi.yml
  format: yaml
  label: Xe Pay API
  slug: payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xe/openapi/xe-payments-openapi.yml
auth_types: []
description: Authentication methods for the Xe Currency Data API and the Xe Pay API
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Xe Authentication
name_suffix: Authentication
oauth_flows: []
overview: Xe declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Xe
provider_slug: xe
scheme_count: 4
schemes:
- evidence: Send your key in the Authorization header as a Bearer token.
  header: Authorization
  how_to_obtain: Create and revoke API keys yourself from the API Keys card on the Xe Currency Data account page.
  location: header
  name: API key (Bearer token)
  type: http-bearer
- evidence: Send your account Username and Password as HTTP Basic credentials on every request, over HTTPS.
  header: Authorization
  how_to_obtain: Your Username and Password are generated when you start your free trial and are shown in the Basic Authentication card on the API page of your account.
  location: header
  name: Basic authentication
  type: http-basic
- api: xe:payments-api
  evidence: For server-to-server integrations, use the client-credentials flow. Keep the access secret on your server, never in browser or mobile code.
  header: Authorization
  how_to_obtain: A generated key consists of an access key and secret key. The secret is shown only once at generation or rotation; store it securely immediately.
  location: header
  name: Pay API access token (client credentials)
  refresh_endpoint: /v2/auth/refresh
  token_endpoint: /v2/auth/token
  type: http-bearer
  verify_endpoint: /v2/auth/verify
- api: xe:payments-api
  evidence: For an OAuth authorization -code integration, also prepare the public HTTPS redirect URL that accepts the code query parameter. Redirect URLs must be registered separately for Sandbox and Production
  flow: authorizationCode
  name: OAuth authorization code
  type: oauth2
slug: xe-authentication
source_filename: xe-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.xe.com/docs/currency-data-api/getting-started
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.xe.com/docs/currency-data-api/getting-started\nsources:\n- https://developers.xe.com/docs/currency-data-api/getting-started\n- https://developers.xe.com/docs/payments-api/getting-started\n- https://developers.xe.com/docs/payments-api/sandbox\ndescription: Authentication methods for the Xe Currency Data API and the Xe Pay API\nschemes:\n- type: http-bearer\n  name: API key (Bearer token)\n  evidence: Send your key in the Authorization header as a Bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create and revoke API keys yourself from the API Keys card on the Xe Currency Data account page.\n- type: http-basic\n  name: Basic authentication\n  evidence: Send your account Username and Password as HTTP Basic credentials on every request, over HTTPS.\n  location: header\n  header: Authorization\n  how_to_obtain: Your Username and Password\
  \ are generated when you start your free trial and are shown in the Basic Authentication card on the\n    API page of your account.\n- type: http-bearer\n  api: xe:payments-api\n  name: Pay API access token (client credentials)\n  location: header\n  header: Authorization\n  evidence: For server-to-server integrations, use the client-credentials flow. Keep the access secret on your server, never in browser or mobile\n    code.\n  token_endpoint: /v2/auth/token\n  refresh_endpoint: /v2/auth/refresh\n  verify_endpoint: /v2/auth/verify\n  how_to_obtain: A generated key consists of an access key and secret key. The secret is shown only once at generation or rotation; store it securely\n    immediately.\n- type: oauth2\n  api: xe:payments-api\n  name: OAuth authorization code\n  flow: authorizationCode\n  evidence: For an OAuth authorization -code integration, also prepare the public HTTPS redirect URL that accepts the code query parameter. Redirect\n    URLs must be registered separately for\
  \ Sandbox and Production\nnote: 'Currency Data API: Bearer API key or HTTP Basic. Pay API: access/secret key exchanged at /v2/auth/token for a Bearer access_token (contract\n  declares bearerAuth), plus a documented OAuth authorization-code integration with registered redirect URLs.'\ndocs: https://developers.xe.com/docs/currency-data-api/getting-started\n"
source_yaml_url: https://artifacts.apis.io/xe/authentication/xe-authentication.yml
summary_line: 4 schemes
tags:
- Payments
- Currency
- Fintech
- Embedded
---
