---
anonymous_access: false
api_key_in: []
api_specs:
- filename: truckstop-booked-rates-api-openapi.yml
  format: yaml
  label: Truckstop Booked Rates API
  slug: truckstop-booked-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-booked-rates-api-openapi.yml
- filename: truckstop-book-it-now-api-openapi.yml
  format: yaml
  label: Truckstop Book It Now API
  slug: truckstop-book-it-now-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-book-it-now-api-openapi.yml
- filename: truckstop-calling-the-authentication-api-api-openapi.yml
  format: yaml
  label: Truckstop Calling the Authentication API
  slug: truckstop-calling-the-authentication-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-calling-the-authentication-api-api-openapi.yml
- filename: truckstop-carrier-hub-api-openapi.yml
  format: yaml
  label: Truckstop Carrier Hub API
  slug: truckstop-carrier-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-carrier-hub-api-openapi.yml
- filename: truckstop-check-a-carrier-s-rmis-certification-status-api-openapi.yml
  format: yaml
  label: Truckstop Check a carrier's RMIS certification status API
  slug: truckstop-check-a-carrier-s-rmis-certification-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-check-a-carrier-s-rmis-certification-status-api-openapi.yml
- filename: truckstop-find-carrier-s-related-to-email-or-phone-api-openapi.yml
  format: yaml
  label: Truckstop Find carrier(s) related to email or phone API
  slug: truckstop-find-carrier-s-related-to-email-or-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-find-carrier-s-related-to-email-or-phone-api-openapi.yml
- filename: truckstop-find-report-by-dot-or-mc-api-openapi.yml
  format: yaml
  label: Truckstop Find report by DOT or MC API
  slug: truckstop-find-report-by-dot-or-mc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-find-report-by-dot-or-mc-api-openapi.yml
- filename: truckstop-manage-your-loads-api-openapi.yml
  format: yaml
  label: Truckstop Manage your loads API
  slug: truckstop-manage-your-loads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-manage-your-loads-api-openapi.yml
- filename: truckstop-posted-rates-api-openapi.yml
  format: yaml
  label: Truckstop Posted Rates API
  slug: truckstop-posted-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-posted-rates-api-openapi.yml
- filename: truckstop-rate-crowd-sourcing-api-openapi.yml
  format: yaml
  label: Truckstop Rate Crowd Sourcing API
  slug: truckstop-rate-crowd-sourcing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-rate-crowd-sourcing-api-openapi.yml
- filename: truckstop-run-risk-factors-analyses-in-bulk-api-openapi.yml
  format: yaml
  label: Truckstop Run risk factors analyses in bulk API
  slug: truckstop-run-risk-factors-analyses-in-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-run-risk-factors-analyses-in-bulk-api-openapi.yml
- filename: truckstop-user-management-api-openapi.yml
  format: yaml
  label: Truckstop User Management API
  slug: truckstop-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-user-management-api-openapi.yml
auth_types: []
description: Truckstop uses OAuth2 token‑based authentication. Tokens are obtained via the Resource Owner Password grant or the Authorization Code grant, then sent as a Bearer token on each API request.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Truckstop Authentication
name_suffix: Authentication
oauth_flows: []
overview: Truckstop declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Truckstop
provider_slug: truckstop
scheme_count: 1
schemes:
- evidence: Send the token as a `Bearer` credential on every call.
  header: Authorization
  how_to_obtain: Use the access token returned from the OAuth2 token endpoint.
  location: header
  name: Bearer
  type: http-bearer
slug: truckstop-authentication
source_filename: truckstop-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.truckstop.com/reference/overview-1.md
source_yaml: "generated: '2026-12-12'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.truckstop.com/reference/overview-1.md\nsources:\n- https://developer.truckstop.com/reference/overview-1.md\n- https://developer.truckstop.com/reference/overview-1\n- https://developer.truckstop.com/reference/getting-test-credentials.md\n- https://developer.truckstop.com/reference/obtain-token-set.md\ndescription: Truckstop uses OAuth2 token‑based authentication. Tokens are obtained via the Resource Owner Password grant or the Authorization\n  Code grant, then sent as a Bearer token on each API request.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Send the token as a `Bearer` credential on every call.\n  location: header\n  header: Authorization\n  how_to_obtain: Use the access token returned from the OAuth2 token endpoint.\ndocs: https://developer.truckstop.com/reference/overview-1.md\nnote: 1 extracted row(s) were dropped because their quote was\
  \ not on the page.\n"
source_yaml_url: https://artifacts.apis.io/truckstop/authentication/truckstop-authentication.yml
summary_line: 1 scheme
tags:
- Freight
- Load Board
- Trucking
- Logistics
- Freight Marketplace
- Carrier Search
- Rate Insights
- Transportation
- Shippers
- Freight Brokerage
---
