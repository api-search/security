---
anonymous_access: false
api_key_in: []
api_specs:
- filename: billingserv-com-checkout-api-openapi.yml
  format: yaml
  label: BillingServ Checkout API
  slug: billingserv-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-checkout-api-openapi.yml
- filename: billingserv-com-country-api-openapi.yml
  format: yaml
  label: BillingServ Country API
  slug: billingserv-com-country-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-country-api-openapi.yml
- filename: billingserv-com-county-api-openapi.yml
  format: yaml
  label: BillingServ County API
  slug: billingserv-com-county-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-county-api-openapi.yml
- filename: billingserv-com-currency-api-openapi.yml
  format: yaml
  label: BillingServ Currency API
  slug: billingserv-com-currency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-currency-api-openapi.yml
- filename: billingserv-com-customer-api-openapi.yml
  format: yaml
  label: BillingServ Customer API
  slug: billingserv-com-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-customer-api-openapi.yml
- filename: billingserv-com-domain-api-openapi.yml
  format: yaml
  label: BillingServ Domain API
  slug: billingserv-com-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-domain-api-openapi.yml
- filename: billingserv-com-group-api-openapi.yml
  format: yaml
  label: BillingServ Group API
  slug: billingserv-com-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-group-api-openapi.yml
- filename: billingserv-com-invoice-api-openapi.yml
  format: yaml
  label: BillingServ Invoice API
  slug: billingserv-com-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-invoice-api-openapi.yml
- filename: billingserv-com-licensing-api-openapi.yml
  format: yaml
  label: BillingServ Licensing API
  slug: billingserv-com-licensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-licensing-api-openapi.yml
- filename: billingserv-com-marketing-api-openapi.yml
  format: yaml
  label: BillingServ Marketing API
  slug: billingserv-com-marketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-marketing-api-openapi.yml
- filename: billingserv-com-module-api-openapi.yml
  format: yaml
  label: BillingServ Module API
  slug: billingserv-com-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-module-api-openapi.yml
- filename: billingserv-com-order-api-openapi.yml
  format: yaml
  label: BillingServ Order API
  slug: billingserv-com-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-order-api-openapi.yml
- filename: billingserv-com-package-api-openapi.yml
  format: yaml
  label: BillingServ Package API
  slug: billingserv-com-package-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-package-api-openapi.yml
- filename: billingserv-com-report-api-openapi.yml
  format: yaml
  label: BillingServ Report API
  slug: billingserv-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-report-api-openapi.yml
- filename: billingserv-com-setting-api-openapi.yml
  format: yaml
  label: BillingServ Setting API
  slug: billingserv-com-setting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-setting-api-openapi.yml
- filename: billingserv-com-support-api-openapi.yml
  format: yaml
  label: BillingServ Support API
  slug: billingserv-com-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-support-api-openapi.yml
- filename: billingserv-com-usage-api-openapi.yml
  format: yaml
  label: BillingServ Usage API
  slug: billingserv-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-usage-api-openapi.yml
- filename: billingserv-com-vpn-api-openapi.yml
  format: yaml
  label: BillingServ VPN API
  slug: billingserv-com-vpn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-vpn-api-openapi.yml
- filename: billingserv-com-webhooks-api-openapi.yml
  format: yaml
  label: BillingServ Webhooks API
  slug: billingserv-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billingserv-com/openapi/billingserv-com-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: BillingServ Authentication
name_suffix: Authentication
oauth_flows: []
overview: BillingServ secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: BillingServ
provider_slug: billingserv-com
scheme_count: 1
schemes:
- bearerFormat: API key
  description: 'Use `Authorization: Bearer <live_api_key>`.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/billingserv-com-openapi.json
  type: http
slug: billingserv-com-authentication
source_filename: billingserv-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: derived\nsource: openapi/billingserv-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API key\n  description: 'Use `Authorization: Bearer <live_api_key>`.'\n  sources:\n  - openapi/billingserv-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/billingserv-com/authentication/billingserv-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Billing
- Invoicing
- Software-as-a-Service
- Payments
- Automation
---
