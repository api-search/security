---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: also-com-authenticate-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Authenticate API
  slug: also-com-authenticate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-authenticate-api-openapi.yml
- filename: also-com-company-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Company API
  slug: also-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-company-api-openapi.yml
- filename: also-com-credit-check-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Credit check API
  slug: also-com-credit-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-credit-check-api-openapi.yml
- filename: also-com-departments-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Departments API
  slug: also-com-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-departments-api-openapi.yml
- filename: also-com-marketplace-price-management-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Marketplace price management API
  slug: also-com-marketplace-price-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-marketplace-price-management-api-openapi.yml
- filename: also-com-marketplace-services-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Marketplace services API
  slug: also-com-marketplace-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-marketplace-services-api-openapi.yml
- filename: also-com-marketplaces-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Marketplaces API
  slug: also-com-marketplaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-marketplaces-api-openapi.yml
- filename: also-com-renew-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Renew API
  slug: also-com-renew-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-renew-api-openapi.yml
- filename: also-com-reports-and-invoices-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Reports and Invoices API
  slug: also-com-reports-and-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-reports-and-invoices-api-openapi.yml
- filename: also-com-reseller-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Reseller API
  slug: also-com-reseller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-reseller-api-openapi.yml
- filename: also-com-security-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Security API
  slug: also-com-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-security-api-openapi.yml
- filename: also-com-special-deal-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Special Deal API
  slug: also-com-special-deal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-special-deal-api-openapi.yml
- filename: also-com-subscription-actions-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Subscription actions API
  slug: also-com-subscription-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-subscription-actions-api-openapi.yml
- filename: also-com-subscription-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Subscription API
  slug: also-com-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-subscription-api-openapi.yml
- filename: also-com-subscription-management-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Subscription management API
  slug: also-com-subscription-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-subscription-management-api-openapi.yml
- filename: also-com-terminate-account-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Terminate account API
  slug: also-com-terminate-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-terminate-account-api-openapi.yml
- filename: also-com-upgrade-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Upgrade API
  slug: also-com-upgrade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-upgrade-api-openapi.yml
- filename: also-com-user-api-openapi.yml
  format: yaml
  label: ALSO Holding AG User API
  slug: also-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-user-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ALSO Holding AG Authentication
name_suffix: Authentication
oauth_flows: []
overview: ALSO Holding AG secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ALSO Holding AG
provider_slug: also-com
scheme_count: 1
schemes:
- in: header
  name: UserSecurity
  parameter: Authenticate
  sources:
  - openapi/also-com-openapi.yml
  type: apiKey
slug: also-com-authentication
source_filename: also-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: derived\nsource: openapi/also-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: UserSecurity\n  type: apiKey\n  in: header\n  parameter: Authenticate\n  sources:\n  - openapi/also-com-openapi.yml\ndocs: https://app.swaggerhub.com/apis/MarketplaceSimpleAPI/MarketplaceSimpleAPI/1.0.0\nsession_flow:\n  note: 'From the spec description: execute GetSessionToken with a Marketplace username and password; send the token in the Authenticate header as \"CCPSessionId <token>\". BeginSessionAuthentication / CompleteSessionAuthentication handle MFA users; the spec says users that must set up MFA receive mfa_setup_required (403). TerminateSessionToken ends the session. A session has the same resources and capabilities as the given user.'\n"
source_yaml_url: https://artifacts.apis.io/also-com/authentication/also-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- IT Distribution
- Cloud Marketplace
- Technology Provider
- B2B
- Reseller
- IoT
- Cybersecurity
---
