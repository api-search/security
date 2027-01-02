---
anonymous_access: false
api_key_in: []
api_specs:
- filename: netlicensing-io-bundle-api-openapi.yml
  format: yaml
  label: NetLicensing Bundle API
  slug: netlicensing-io-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-bundle-api-openapi.yml
- filename: netlicensing-io-license-api-openapi.yml
  format: yaml
  label: NetLicensing License API
  slug: netlicensing-io-license-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-license-api-openapi.yml
- filename: netlicensing-io-licensee-api-openapi.yml
  format: yaml
  label: NetLicensing Licensee API
  slug: netlicensing-io-licensee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-licensee-api-openapi.yml
- filename: netlicensing-io-licensetemplate-api-openapi.yml
  format: yaml
  label: NetLicensing License Template API
  slug: netlicensing-io-licensetemplate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-licensetemplate-api-openapi.yml
- filename: netlicensing-io-licensingmodel-api-openapi.yml
  format: yaml
  label: NetLicensing Licensing Model API
  slug: netlicensing-io-licensingmodel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-licensingmodel-api-openapi.yml
- filename: netlicensing-io-notification-api-openapi.yml
  format: yaml
  label: NetLicensing Notification API
  slug: netlicensing-io-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-notification-api-openapi.yml
- filename: netlicensing-io-product-api-openapi.yml
  format: yaml
  label: NetLicensing Product API
  slug: netlicensing-io-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-product-api-openapi.yml
- filename: netlicensing-io-productmodule-api-openapi.yml
  format: yaml
  label: NetLicensing Product Module API
  slug: netlicensing-io-productmodule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-productmodule-api-openapi.yml
- filename: netlicensing-io-reporting-api-openapi.yml
  format: yaml
  label: NetLicensing Reporting API
  slug: netlicensing-io-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-reporting-api-openapi.yml
- filename: netlicensing-io-token-api-openapi.yml
  format: yaml
  label: NetLicensing Token API
  slug: netlicensing-io-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-token-api-openapi.yml
- filename: netlicensing-io-transaction-api-openapi.yml
  format: yaml
  label: NetLicensing Transaction API
  slug: netlicensing-io-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-transaction-api-openapi.yml
- filename: netlicensing-io-utility-api-openapi.yml
  format: yaml
  label: NetLicensing Utility API
  slug: netlicensing-io-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-utility-api-openapi.yml
- filename: netlicensing-io-payment-method-api-openapi.yml
  format: yaml
  label: NetLicensing Payment Method API
  slug: netlicensing-io-payment-method-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-payment-method-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: NetLicensing Authentication
name_suffix: Authentication
oauth_flows: []
overview: NetLicensing secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: NetLicensing
provider_slug: netlicensing-io
scheme_count: 2
schemes:
- description: Vendor account username and password (role `ROLE_VENDOR`).
  name: vendorBasic
  scheme: basic
  sources:
  - openapi/netlicensing-io-openapi.yml
  - https://netlicensing.io/wiki/security
  type: http
- description: Username must be the literal `apiKey`; password is the API key (APIKEY token number). Role comes from the key's `apiKeyRole`.
  docs_text: Access to the REST services with an API key is the same as with Basic authentication, except that username is fixed to the value “ apiKey" (without quotation marks) and the actual API key should be provided in the password field.
  name: apiKeyBasic
  scheme: basic
  sources:
  - openapi/netlicensing-io-openapi.yml
  - https://netlicensing.io/wiki/security
  type: http
slug: netlicensing-io-authentication
source_filename: netlicensing-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://netlicensing.io/wiki/security\ndocs: https://netlicensing.io/wiki/security\nsummary:\n  types:\n  - http\nschemes:\n- name: vendorBasic\n  type: http\n  scheme: basic\n  description: Vendor account username and password (role `ROLE_VENDOR`).\n  sources:\n  - openapi/netlicensing-io-openapi.yml\n  - https://netlicensing.io/wiki/security\n- name: apiKeyBasic\n  type: http\n  scheme: basic\n  description: Username must be the literal `apiKey`; password is the API key (APIKEY token number). Role comes\n    from the key's `apiKeyRole`.\n  docs_text: Access to the REST services with an API key is the same as with Basic authentication, except that username\n    is fixed to the value “ apiKey\" (without quotation marks) and the actual API key should be provided in the password\n    field.\n  sources:\n  - openapi/netlicensing-io-openapi.yml\n  - https://netlicensing.io/wiki/security\napi_key_roles:\n- role: Licensee\n  id:\
  \ ROLE_APIKEY_LICENSEE\n  access: validate and transfer, create shop token\n- role: Analytics\n  id: ROLE_APIKEY_ANALYTICS\n  access: Licensee + get / list for all entities\n- role: Operation\n  id: ROLE_APIKEY_OPERATION\n  access: Analytics + CRUD for licensee and license\n- role: Maintenance\n  id: ROLE_APIKEY_MAINTENANCE\n  access: Operation + CRUD for product / product module / license template\n- role: Admin\n  id: ROLE_APIKEY_ADMIN\n  access: Full access, same as login/password (with few exceptions)\nkey_issuance: Management Console (Settings -> API Keys) or the token service (createToken tokenType=APIKEY)\nenterprise_sso: OpenID Connect sign-in for the console (Enterprise)\n"
source_yaml_url: https://artifacts.apis.io/netlicensing-io/authentication/netlicensing-io-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Software Licensing
- Licensing as a Service
- Entitlements
- Subscription
- Monetization
- MCP
- Software-as-a-Service
---
