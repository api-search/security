---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vardic-dev-account-api-openapi.yml
  format: yaml
  label: Vardic Account API
  slug: vardic-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-account-api-openapi.yml
- filename: vardic-dev-companies-api-openapi.yml
  format: yaml
  label: Vardic Companies API
  slug: vardic-dev-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-companies-api-openapi.yml
- filename: vardic-dev-fuel-api-openapi.yml
  format: yaml
  label: Vardic Fuel API
  slug: vardic-dev-fuel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-fuel-api-openapi.yml
- filename: vardic-dev-postcodes-api-openapi.yml
  format: yaml
  label: Vardic Postcodes API
  slug: vardic-dev-postcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-postcodes-api-openapi.yml
- filename: vardic-dev-sanctions-api-openapi.yml
  format: yaml
  label: Vardic Sanctions API
  slug: vardic-dev-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-sanctions-api-openapi.yml
- filename: vardic-dev-vat-api-openapi.yml
  format: yaml
  label: Vardic VAT API
  slug: vardic-dev-vat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-vat-api-openapi.yml
- filename: vardic-dev-vehicles-api-openapi.yml
  format: yaml
  label: Vardic Vehicles API
  slug: vardic-dev-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-vehicles-api-openapi.yml
- filename: vardic-dev-watches-api-openapi.yml
  format: yaml
  label: Vardic Watches API
  slug: vardic-dev-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-watches-api-openapi.yml
auth_types: []
description: Authentication methods for Vardic API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Vardic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vardic declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Vardic
provider_slug: vardic-dev
scheme_count: 2
schemes:
- evidence: Send the key in the x-api-key header.
  header: x-api-key
  how_to_obtain: Get a free API key
  location: header
  name: x-api-key
  type: apiKey
- evidence: 'Authorization: Bearer <key> works too, which suits MCP clients and HTTP tools that only set that header.'
  header: Authorization
  how_to_obtain: Get a free API key
  location: header
  name: Authorization
  type: http-bearer
slug: vardic-dev-authentication
source_filename: vardic-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://vardic.dev/docs/authentication
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vardic.dev/docs/authentication\nsources:\n- https://vardic.dev/docs/authentication\n- https://vardic.dev/docs\n- https://vardic.dev/docs/ai-agents\ndescription: Authentication methods for Vardic API\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: Send the key in the x-api-key header.\n  location: header\n  header: x-api-key\n  how_to_obtain: Get a free API key\n- type: http-bearer\n  name: Authorization\n  evidence: 'Authorization: Bearer <key> works too, which suits MCP clients and HTTP tools that only set that header.'\n  location: header\n  header: Authorization\n  how_to_obtain: Get a free API key\ndocs: https://vardic.dev/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/vardic-dev/authentication/vardic-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- United Kingdom
- Vehicle Data
- Company Info
- Sanctions
---
