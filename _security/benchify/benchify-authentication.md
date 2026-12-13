---
anonymous_access: false
api_key_in: []
api_specs:
- filename: benchify-contracts-api-openapi.yml
  format: yaml
  label: Benchify Contracts API
  slug: benchify-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchify/openapi/benchify-contracts-api-openapi.yml
- filename: benchify-health-api-openapi.yml
  format: yaml
  label: Benchify Health API
  slug: benchify-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchify/openapi/benchify-health-api-openapi.yml
- filename: benchify-optimization-api-openapi.yml
  format: yaml
  label: Benchify Optimization API
  slug: benchify-optimization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchify/openapi/benchify-optimization-api-openapi.yml
- filename: benchify-redlines-api-openapi.yml
  format: yaml
  label: Benchify Redlines API
  slug: benchify-redlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchify/openapi/benchify-redlines-api-openapi.yml
- filename: benchify-test-data-api-openapi.yml
  format: yaml
  label: Benchify Test Data API
  slug: benchify-test-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchify/openapi/benchify-test-data-api-openapi.yml
- filename: benchify-users-api-openapi.yml
  format: yaml
  label: Benchify Users API
  slug: benchify-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchify/openapi/benchify-users-api-openapi.yml
auth_types: []
description: Authentication methods for Benchify API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Benchify Authentication
name_suffix: Authentication
oauth_flows: []
overview: Benchify declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Benchify
provider_slug: benchify
scheme_count: 2
schemes:
- evidence: 'Pass a Clerk session JWT or API key as a Bearer token:'
  header: Authorization
  how_to_obtain: Obtain a Clerk session JWT from the Clerk frontend SDK after user login, or create an API key (prefixed with `ak_`) via the Organizations API.
  location: header
  name: Bearer token (recommended)
  type: http-bearer
- evidence: For backwards compatibility you can pass an API key via the `X-API-Key` header.
  header: X-API-Key
  how_to_obtain: Create an API key via the Organizations API (`POST https://api.benchify.com/api/v1/organizations/{org_id}/api-keys`).
  location: header
  name: API key header (legacy, not supported by SDK)
  type: apiKey
slug: benchify-authentication
source_filename: benchify-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.benchify.com/authentication.md
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.benchify.com/authentication.md\nsources:\n- https://docs.benchify.com/authentication.md\n- https://docs.benchify.com/authentication\n- https://docs.benchify.com/quickstart.md\n- https://docs.benchify.com/quickstart\ndescription: Authentication methods for Benchify API\nschemes:\n- type: http-bearer\n  name: Bearer token (recommended)\n  evidence: 'Pass a Clerk session JWT or API key as a Bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a Clerk session JWT from the Clerk frontend SDK after user login, or create an API key (prefixed with `ak_`) via the Organizations\n    API.\n- type: apiKey\n  name: API key header (legacy, not supported by SDK)\n  evidence: For backwards compatibility you can pass an API key via the `X-API-Key` header.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create an API key via the Organizations\
  \ API (`POST https://api.benchify.com/api/v1/organizations/{org_id}/api-keys`).\nnote: No OAuth2 flows are documented.\ndocs: https://docs.benchify.com/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/benchify/authentication/benchify-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Healthcare
- Benefits
- Contract Management
- Software-as-a-Service
---
