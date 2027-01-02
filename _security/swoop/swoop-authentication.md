---
anonymous_access: false
api_key_in: []
api_specs:
- filename: swoop-checkout-sessions-api-openapi.yml
  format: yaml
  label: Swoop Checkout sessions API
  slug: swoop-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swoop/openapi/swoop-checkout-sessions-api-openapi.yml
- filename: swoop-customers-api-openapi.yml
  format: yaml
  label: Swoop Customers API
  slug: swoop-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swoop/openapi/swoop-customers-api-openapi.yml
- filename: swoop-payments-api-openapi.yml
  format: yaml
  label: Swoop Payments API
  slug: swoop-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swoop/openapi/swoop-payments-api-openapi.yml
- filename: swoop-webhooks-api-openapi.yml
  format: yaml
  label: Swoop Webhooks API
  slug: swoop-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swoop/openapi/swoop-webhooks-api-openapi.yml
- filename: swoop-refunds-api-openapi.yml
  format: yaml
  label: Swoop Refunds API
  slug: swoop-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swoop/openapi/swoop-refunds-api-openapi.yml
auth_types: []
description: Authentication for Swoop API uses a secret key provided as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Swoop Authentication
name_suffix: Authentication
oauth_flows: []
overview: Swoop declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Swoop
provider_slug: swoop
scheme_count: 1
schemes:
- evidence: '--header "Authorization: Bearer $SWOOP_KEY"'
  header: Authorization
  how_to_obtain: Create a secret key under **Test API keys** in the Swoop dashboard; the key starts with `sk_test_`.
  location: header
  name: Bearer token
  type: http-bearer
slug: swoop-authentication
source_filename: swoop-authentication.yml
source_heading: Authentication Profile
source_url: https://swoop.com.ng/payments/docs/quickstart.md
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://swoop.com.ng/payments/docs/quickstart.md\nsources:\n- https://swoop.com.ng/payments/docs/quickstart.md\ndescription: Authentication for Swoop API uses a secret key provided as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: '--header \"Authorization: Bearer $SWOOP_KEY\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a secret key under **Test API keys** in the Swoop dashboard; the key starts with `sk_test_`.\ndocs: https://swoop.com.ng/payments/docs/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/swoop/authentication/swoop-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Food Delivery
- E-Commerce
- Payments
- Africa
- Nigeria
- Super App
- Mobile App
- Consumer
---
