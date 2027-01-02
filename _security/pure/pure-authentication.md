---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pure-execution-api-openapi.yml
  format: yaml
  label: Pure Execution API
  slug: pure-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-execution-api-openapi.yml
- filename: pure-inventory-api-openapi.yml
  format: yaml
  label: Pure Inventory API
  slug: pure-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-inventory-api-openapi.yml
- filename: pure-listings-api-openapi.yml
  format: yaml
  label: Pure Listings API
  slug: pure-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-listings-api-openapi.yml
- filename: pure-listings-legacy-api-openapi.yml
  format: yaml
  label: Pure Listings (Legacy) API
  slug: pure-listings-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-listings-legacy-api-openapi.yml
- filename: pure-marketplace-api-openapi.yml
  format: yaml
  label: Pure Marketplace API
  slug: pure-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-marketplace-api-openapi.yml
- filename: pure-offers-api-openapi.yml
  format: yaml
  label: Pure Offers API
  slug: pure-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-offers-api-openapi.yml
- filename: pure-offers-legacy-api-openapi.yml
  format: yaml
  label: Pure Offers (Legacy) API
  slug: pure-offers-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-offers-legacy-api-openapi.yml
- filename: pure-orders-api-openapi.yml
  format: yaml
  label: Pure Orders API
  slug: pure-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-orders-api-openapi.yml
- filename: pure-organization-api-openapi.yml
  format: yaml
  label: Pure Organization API
  slug: pure-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-organization-api-openapi.yml
- filename: pure-products-api-openapi.yml
  format: yaml
  label: Pure Products API
  slug: pure-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-products-api-openapi.yml
- filename: pure-products-legacy-api-openapi.yml
  format: yaml
  label: Pure Products (Legacy) API
  slug: pure-products-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-products-legacy-api-openapi.yml
- filename: pure-root-api-openapi.yml
  format: yaml
  label: Pure Root API
  slug: pure-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-root-api-openapi.yml
- filename: pure-vault-api-openapi.yml
  format: yaml
  label: Pure Vault API
  slug: pure-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-vault-api-openapi.yml
auth_types: []
description: Pure API uses API key authentication.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pure Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pure declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pure
provider_slug: pure
scheme_count: 1
schemes:
- evidence: Every request sends an API key in the `x-api-key` header.
  header: x-api-key
  how_to_obtain: Create a key on the API Keys dashboard (https://www.collectpure.com/dashboard/api-keys).
  location: header
  name: API Key
  type: apiKey
slug: pure-authentication
source_filename: pure-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.collectpure.com/api-reference/authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.collectpure.com/api-reference/authentication.md\nsources:\n- https://docs.collectpure.com/api-reference/authentication.md\n- https://docs.collectpure.com/api-reference/quickstart.md\ndescription: Pure API uses API key authentication.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Every request sends an API key in the `x-api-key` header.\n  location: header\n  header: x-api-key\n  how_to_obtain: Create a key on the API Keys dashboard (https://www.collectpure.com/dashboard/api-keys).\ndocs: https://docs.collectpure.com/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/pure/authentication/pure-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Precious Metals
- Marketplace
- Bullion
- Coins
- Trading
- Commerce
- Vault
---
