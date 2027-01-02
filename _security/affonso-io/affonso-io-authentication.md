---
anonymous_access: false
api_key_in: []
api_specs:
- filename: affonso-io-affiliate-finder-api-openapi.yml
  format: yaml
  label: Affonso Affiliate Finder API
  slug: affonso-io-affiliate-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-affiliate-finder-api-openapi.yml
- filename: affonso-io-affiliates-api-openapi.yml
  format: yaml
  label: Affonso Affiliates API
  slug: affonso-io-affiliates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-affiliates-api-openapi.yml
- filename: affonso-io-billing-api-openapi.yml
  format: yaml
  label: Affonso Billing API
  slug: affonso-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-billing-api-openapi.yml
- filename: affonso-io-clicks-api-openapi.yml
  format: yaml
  label: Affonso Clicks API
  slug: affonso-io-clicks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-clicks-api-openapi.yml
- filename: affonso-io-commissions-api-openapi.yml
  format: yaml
  label: Affonso Commissions API
  slug: affonso-io-commissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-commissions-api-openapi.yml
- filename: affonso-io-conversions-api-openapi.yml
  format: yaml
  label: Affonso Conversions API
  slug: affonso-io-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-conversions-api-openapi.yml
- filename: affonso-io-coupons-api-openapi.yml
  format: yaml
  label: Affonso Coupons API
  slug: affonso-io-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-coupons-api-openapi.yml
- filename: affonso-io-discovery-api-openapi.yml
  format: yaml
  label: Affonso Discovery API
  slug: affonso-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-discovery-api-openapi.yml
- filename: affonso-io-embed-api-openapi.yml
  format: yaml
  label: Affonso Embed API
  slug: affonso-io-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-embed-api-openapi.yml
- filename: affonso-io-events-api-openapi.yml
  format: yaml
  label: Affonso Events API
  slug: affonso-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-events-api-openapi.yml
- filename: affonso-io-fraud-events-api-openapi.yml
  format: yaml
  label: Affonso Fraud Events API
  slug: affonso-io-fraud-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-fraud-events-api-openapi.yml
- filename: affonso-io-marketplace-api-openapi.yml
  format: yaml
  label: Affonso Marketplace API
  slug: affonso-io-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-marketplace-api-openapi.yml
- filename: affonso-io-onboarding-api-openapi.yml
  format: yaml
  label: Affonso Onboarding API
  slug: affonso-io-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-onboarding-api-openapi.yml
- filename: affonso-io-payouts-api-openapi.yml
  format: yaml
  label: Affonso Payouts API
  slug: affonso-io-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-payouts-api-openapi.yml
- filename: affonso-io-program-settings-api-openapi.yml
  format: yaml
  label: Affonso Program Settings API
  slug: affonso-io-program-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-program-settings-api-openapi.yml
- filename: affonso-io-promotion-urls-api-openapi.yml
  format: yaml
  label: Affonso Promotion URLs API
  slug: affonso-io-promotion-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-promotion-urls-api-openapi.yml
- filename: affonso-io-referrals-api-openapi.yml
  format: yaml
  label: Affonso Referrals API
  slug: affonso-io-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-referrals-api-openapi.yml
- filename: affonso-io-signups-api-openapi.yml
  format: yaml
  label: Affonso Signups API
  slug: affonso-io-signups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-signups-api-openapi.yml
- filename: affonso-io-sources-api-openapi.yml
  format: yaml
  label: Affonso Sources API
  slug: affonso-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-sources-api-openapi.yml
- filename: affonso-io-tags-api-openapi.yml
  format: yaml
  label: Affonso Tags API
  slug: affonso-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-tags-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Affonso Authentication
name_suffix: Authentication
oauth_flows: []
overview: Affonso secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Affonso
provider_slug: affonso-io
scheme_count: 1
schemes:
- bearerFormat: API Key
  description: API key authentication. Prefix with 'sk_live_' for production or 'sk_dev_' for development.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/affonso-io-openapi.yml
  type: http
slug: affonso-io-authentication
source_filename: affonso-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/affonso-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: API key authentication. Prefix with 'sk_live_' for production or 'sk_dev_' for\n    development.\n  sources:\n  - openapi/affonso-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/affonso-io/authentication/affonso-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Affiliate Marketing
- Partner Programs
- Referrals
- Commissions
- Payouts
- Software-as-a-Service
- MCP
---
