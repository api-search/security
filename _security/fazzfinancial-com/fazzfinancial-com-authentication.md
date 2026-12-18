---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fazzfinancial-com-banks-api-openapi.yml
  format: yaml
  label: Fazz Banks API
  slug: fazzfinancial-com-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-banks-api-openapi.yml
- filename: fazzfinancial-com-customer-profiles-api-openapi.yml
  format: yaml
  label: Fazz Customer Profiles API
  slug: fazzfinancial-com-customer-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-customer-profiles-api-openapi.yml
- filename: fazzfinancial-com-disbursements-api-openapi.yml
  format: yaml
  label: Fazz Disbursements API
  slug: fazzfinancial-com-disbursements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-disbursements-api-openapi.yml
- filename: fazzfinancial-com-kyc-api-openapi.yml
  format: yaml
  label: Fazz Kyc API
  slug: fazzfinancial-com-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-kyc-api-openapi.yml
- filename: fazzfinancial-com-overviews-api-openapi.yml
  format: yaml
  label: Fazz Overviews API
  slug: fazzfinancial-com-overviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-overviews-api-openapi.yml
- filename: fazzfinancial-com-payment-links-api-openapi.yml
  format: yaml
  label: Fazz Payment Links API
  slug: fazzfinancial-com-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-payment-links-api-openapi.yml
- filename: fazzfinancial-com-payment-methods-api-openapi.yml
  format: yaml
  label: Fazz Payment Methods API
  slug: fazzfinancial-com-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-payment-methods-api-openapi.yml
- filename: fazzfinancial-com-payments-api-openapi.yml
  format: yaml
  label: Fazz Payments API
  slug: fazzfinancial-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-payments-api-openapi.yml
- filename: fazzfinancial-com-validation-services-api-openapi.yml
  format: yaml
  label: Fazz Validation Services API
  slug: fazzfinancial-com-validation-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-validation-services-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Fazz Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fazz declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Fazz
provider_slug: fazzfinancial-com
scheme_count: 1
schemes:
- credential_location: Authorization header (HTTP Basic, -u <api_key>:<secret>)
  description: Authentication to the API is performed via HTTP Basic Auth. Provide your API key as the basic auth username value, and apply the secret key as the password.
  key_management: API keys and secrets are generated on the Fazz Business dashboard Developer Tools page ("Generate Secret Key"); the secret key is shown only once. Separate keys for Sandbox mode and Live mode.
  key_prefixes:
    live: live_
    test: test_
  name: sec0
  scheme: basic
  transport: All API requests must be made over HTTPS. Calls made over plain HTTP will fail.
  type: http
slug: fazzfinancial-com-authentication
source_filename: fazzfinancial-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource:\n- https://docs.fazz.com/docs/authentication-1\n- https://docs.fazz.com/v4-SG/docs/authentication\ndocs: https://docs.fazz.com/docs/authentication-1\nschemes:\n- name: sec0\n  type: http\n  scheme: basic\n  description: \"Authentication to the API is performed via HTTP Basic Auth. Provide your API key as the basic auth username value, and apply the secret key as the password.\"\n  credential_location: Authorization header (HTTP Basic, -u <api_key>:<secret>)\n  key_management: API keys and secrets are generated on the Fazz Business dashboard Developer Tools page (\"Generate Secret Key\"); the secret key is shown only once. Separate keys for Sandbox mode and Live mode.\n  key_prefixes:\n    live: live_\n    test: test_\n  transport: \"All API requests must be made over HTTPS. Calls made over plain HTTP will fail.\"\noauth2: false\nnote: Both OpenAPI files declare a single http/basic scheme (sec0). No OAuth, scopes or per-key\
  \ permissions are documented. The `test_` prefix is read from the docs' auth example key; the `live_` prefix from the Getting Started go-live checklist (\"The API key should start with `live_`\").\n"
source_yaml_url: https://artifacts.apis.io/fazzfinancial-com/authentication/fazzfinancial-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Fintech
- Payments
- Disbursements
- Virtual Accounts
- Payment Links
- Southeast Asia
- Indonesia
- Singapore
---
