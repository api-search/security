---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fleetwire-account-api-openapi.yml
  format: yaml
  label: Fleetwire Account API
  slug: fleetwire-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-account-api-openapi.yml
- filename: fleetwire-bookings-api-openapi.yml
  format: yaml
  label: Fleetwire Bookings API
  slug: fleetwire-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-bookings-api-openapi.yml
- filename: fleetwire-catalog-api-openapi.yml
  format: yaml
  label: Fleetwire Catalog API
  slug: fleetwire-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-catalog-api-openapi.yml
- filename: fleetwire-customers-api-openapi.yml
  format: yaml
  label: Fleetwire Customers API
  slug: fleetwire-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-customers-api-openapi.yml
- filename: fleetwire-listings-api-openapi.yml
  format: yaml
  label: Fleetwire Listings API
  slug: fleetwire-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-listings-api-openapi.yml
- filename: fleetwire-partner-api-charges-api-openapi.yml
  format: yaml
  label: 'Fleetwire Partner API: Charges API'
  slug: fleetwire-partner-api-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partner-api-charges-api-openapi.yml
- filename: fleetwire-partner-api-companies-api-openapi.yml
  format: yaml
  label: 'Fleetwire Partner API: Companies API'
  slug: fleetwire-partner-api-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partner-api-companies-api-openapi.yml
- filename: fleetwire-partner-api-vehicles-and-rentals-api-openapi.yml
  format: yaml
  label: 'Fleetwire Partner API: Vehicles and rentals API'
  slug: fleetwire-partner-api-vehicles-and-rentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partner-api-vehicles-and-rentals-api-openapi.yml
- filename: fleetwire-partnerapicharges-api-openapi.yml
  format: yaml
  label: Fleetwire Partner API Charges API
  slug: fleetwire-partnerapicharges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partnerapicharges-api-openapi.yml
- filename: fleetwire-partnerapicompanies-api-openapi.yml
  format: yaml
  label: Fleetwire Partner API Companies API
  slug: fleetwire-partnerapicompanies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partnerapicompanies-api-openapi.yml
- filename: fleetwire-partnerapivehiclesandrentals-api-openapi.yml
  format: yaml
  label: Fleetwire Partner API Vehicles And Rentals API
  slug: fleetwire-partnerapivehiclesandrentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partnerapivehiclesandrentals-api-openapi.yml
- filename: fleetwire-quotes-api-openapi.yml
  format: yaml
  label: Fleetwire Quotes API
  slug: fleetwire-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-quotes-api-openapi.yml
- filename: fleetwire-webhooks-api-openapi.yml
  format: yaml
  label: Fleetwire Webhooks API
  slug: fleetwire-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Fleetwire Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fleetwire secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Fleetwire
provider_slug: fleetwire
scheme_count: 1
schemes:
- description: 'An API token from **Settings → API tokens** in Fleetwire, sent as `Authorization: Bearer …`. Each token carries scopes: `read` for every GET, plus write scopes such as `bookings:write`.'
  name: apiToken
  scheme: bearer
  sources:
  - openapi/fleetwire-openapi.json
  type: http
slug: fleetwire-authentication
source_filename: fleetwire-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/fleetwire-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiToken\n  type: http\n  scheme: bearer\n  description: 'An API token from **Settings → API tokens** in Fleetwire, sent as `Authorization:\n    Bearer …`. Each token carries scopes: `read` for every GET, plus write scopes such as `bookings:write`.'\n  sources:\n  - openapi/fleetwire-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/fleetwire/authentication/fleetwire-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Booking
- Rentals
- Fleet Management
- Software-as-a-Service
---
