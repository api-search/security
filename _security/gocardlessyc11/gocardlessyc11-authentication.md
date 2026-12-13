---
anonymous_access: false
api_key_in: []
api_specs:
- filename: gocardlessyc11-api-reference-openapi-generated.yml
  format: yaml
  label: GoCardless API Reference API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardlessyc11/openapi/_ae-authored/gocardlessyc11-api-reference-openapi-generated.yml
- filename: gocardlessyc11-bank-account-data-openapi-generated.yml
  format: yaml
  label: GoCardless Overview API
  slug: bank-account-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardlessyc11/openapi/_ae-authored/gocardlessyc11-bank-account-data-openapi-generated.yml
auth_types: []
description: Authentication methods for GoCardless API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: GoCardless Authentication
name_suffix: Authentication
oauth_flows: []
overview: GoCardless declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: GoCardless
provider_slug: gocardlessyc11
scheme_count: 2
schemes:
- evidence: 'After creating an access token in the dashboard, pass it in an Authorization header using the bearer scheme : Authorization : Bearer TOP_SECRET_ACCESS_TOKEN'
  header: Authorization
  how_to_obtain: Create an access token in the GoCardless dashboard.
  location: header
  name: Access Token
  type: http-bearer
- authorize_url: https://connect.gocardless.com/oauth/authorize
  evidence: The GoCardless OAuth API conforms to the OAuth 2.0 spec and works with standard OAuth client libraries available in most languages.
  header: Authorization
  how_to_obtain: Create an app in the GoCardless dashboard to obtain client_id and client_secret, then follow the OAuth flow to exchange a code for an access token.
  location: header
  name: OAuth 2.0
  scopes:
  - read_write
  - read_only
  type: oauth2
slug: gocardlessyc11-authentication
source_filename: gocardlessyc11-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.gocardless.com/docs/send-money/strong-customer-authentication
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.gocardless.com/docs/send-money/strong-customer-authentication\nsources:\n- https://docs.gocardless.com/docs/send-money/strong-customer-authentication\n- https://docs.gocardless.com/docs/api-reference/oauth-reference\n- https://docs.gocardless.com/docs/partner-integrations/connect-your-merchants\n- https://docs.gocardless.com/docs/api-reference/making-requests\ndescription: Authentication methods for GoCardless API\nschemes:\n- type: http-bearer\n  name: Access Token\n  evidence: 'After creating an access token in the dashboard, pass it in an Authorization header using the bearer scheme : Authorization : Bearer\n    TOP_SECRET_ACCESS_TOKEN'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an access token in the GoCardless dashboard.\n- type: oauth2\n  name: OAuth 2.0\n  evidence: The GoCardless OAuth API conforms to the OAuth 2.0 spec and works with\
  \ standard OAuth client libraries available in most languages.\n  location: header\n  header: Authorization\n  authorize_url: https://connect.gocardless.com/oauth/authorize\n  scopes:\n  - read_write\n  - read_only\n  how_to_obtain: Create an app in the GoCardless dashboard to obtain client_id and client_secret, then follow the OAuth flow to exchange a code\n    for an access token.\ndocs: https://docs.gocardless.com/docs/send-money/strong-customer-authentication\n"
source_yaml_url: https://artifacts.apis.io/gocardlessyc11/authentication/gocardlessyc11-authentication.yml
summary_line: 2 schemes
tags:
- Payments
- Fintech
- Direct Debit
- Recurring Payments
---
