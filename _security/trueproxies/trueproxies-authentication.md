---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trueproxies-analytics-api-openapi.yml
  format: yaml
  label: TrueProxies Analytics API
  slug: trueproxies-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-analytics-api-openapi.yml
- filename: trueproxies-catalog-api-openapi.yml
  format: yaml
  label: TrueProxies Catalog API
  slug: trueproxies-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-catalog-api-openapi.yml
- filename: trueproxies-invoices-api-openapi.yml
  format: yaml
  label: TrueProxies Invoices API
  slug: trueproxies-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-invoices-api-openapi.yml
- filename: trueproxies-me-api-openapi.yml
  format: yaml
  label: TrueProxies Me API
  slug: trueproxies-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-me-api-openapi.yml
- filename: trueproxies-services-api-openapi.yml
  format: yaml
  label: TrueProxies Services API
  slug: trueproxies-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-services-api-openapi.yml
- filename: trueproxies-locations-api-openapi.yml
  format: yaml
  label: TrueProxies Locations API
  slug: trueproxies-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-locations-api-openapi.yml
- filename: trueproxies-reseller-api-openapi.yml
  format: yaml
  label: TrueProxies Reseller API
  slug: trueproxies-reseller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-reseller-api-openapi.yml
- filename: trueproxies-saved-card-api-openapi.yml
  format: yaml
  label: TrueProxies Saved Card API
  slug: trueproxies-saved-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-saved-card-api-openapi.yml
- filename: trueproxies-wallet-api-openapi.yml
  format: yaml
  label: TrueProxies Wallet API
  slug: trueproxies-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-wallet-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TrueProxies Authentication
name_suffix: Authentication
oauth_flows: []
overview: TrueProxies secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TrueProxies
provider_slug: trueproxies
scheme_count: 1
schemes:
- bearerFormat: API key
  description: 'Send Authorization: Bearer tp_api_… . Create a named, scoped key in the customer dashboard. Keys expire after 30, 90 or 365 days and can be revoked immediately.'
  name: customerAPIKey
  scheme: bearer
  sources:
  - openapi/trueproxies-openapi.yml
  type: http
slug: trueproxies-authentication
source_filename: trueproxies-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-09-23'\nmethod: derived\nsource: openapi/trueproxies-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: customerAPIKey\n  type: http\n  scheme: bearer\n  bearerFormat: API key\n  description: 'Send Authorization: Bearer tp_api_… . Create a named, scoped key in the customer\n    dashboard. Keys expire after 30, 90 or 365 days and can be revoked immediately.'\n  sources:\n  - openapi/trueproxies-openapi.yml\nkey_scopes:\n  note: Permission scopes named in the operation descriptions of the provider OpenAPI; they are API-key scopes, not OAuth scopes.\n  scopes: [services:read, proxy:read, proxy:write, billing:read, billing:write, reseller:read, reseller:purchase]\n"
source_yaml_url: https://artifacts.apis.io/trueproxies/authentication/trueproxies-authentication.yml
summary_line: http · 1 scheme
tags:
- Proxies
- Residential Proxies
- ISP Proxies
- Mobile Proxies
- Web Scraping
- Networking
- IPv6
- SOCKS5
- Data Collection
---
