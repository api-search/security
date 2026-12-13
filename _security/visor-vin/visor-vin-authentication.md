---
anonymous_access: false
api_key_in: []
api_specs:
- filename: visor-vin-dealers-api-openapi.yml
  format: yaml
  label: Visor Dealers API
  slug: visor-vin-dealers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visor-vin/openapi/visor-vin-dealers-api-openapi.yml
- filename: visor-vin-inventory-api-openapi.yml
  format: yaml
  label: Visor Inventory API
  slug: visor-vin-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visor-vin/openapi/visor-vin-inventory-api-openapi.yml
- filename: visor-vin-search-api-openapi.yml
  format: yaml
  label: Visor Search API
  slug: visor-vin-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visor-vin/openapi/visor-vin-search-api-openapi.yml
- filename: visor-vin-specs-api-openapi.yml
  format: yaml
  label: Visor Specs API
  slug: visor-vin-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visor-vin/openapi/visor-vin-specs-api-openapi.yml
- filename: visor-vin-usage-api-openapi.yml
  format: yaml
  label: Visor Usage API
  slug: visor-vin-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visor-vin/openapi/visor-vin-usage-api-openapi.yml
auth_types: []
description: Visor Public API authentication methods
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Visor Authentication
name_suffix: Authentication
oauth_flows: []
overview: Visor declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Visor
provider_slug: visor-vin
scheme_count: 2
schemes:
- evidence: 'Send API keys in the Authorization header:'
  header: Authorization
  how_to_obtain: Create and revoke keys from the Visor dashboard credentials area.
  location: header
  name: API Key
  type: http-bearer
- evidence: Clients that support OAuth let you sign in to Visor and pick your account.
  how_to_obtain: Sign in to Visor via the connector UI; automatic OAuth client registration is used.
  name: MCP OAuth
  type: oauth2
slug: visor-vin-authentication
source_filename: visor-vin-authentication.yml
source_heading: Authentication Profile
source_url: https://visor.vin/signin?from=%2Faccount%2Fapi&reason=not-authenticated
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://visor.vin/signin?from=%2Faccount%2Fapi&reason=not-authenticated\nsources:\n- https://visor.vin/signin?from=%2Faccount%2Fapi&reason=not-authenticated\n- https://api.visor.vin/docs/authentication\n- https://api.visor.vin/docs/quickstart\n- https://api.visor.vin/docs/mcp-setup\ndescription: Visor Public API authentication methods\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Send API keys in the Authorization header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create and revoke keys from the Visor dashboard credentials area.\n- type: oauth2\n  name: MCP OAuth\n  evidence: Clients that support OAuth let you sign in to Visor and pick your account.\n  how_to_obtain: Sign in to Visor via the connector UI; automatic OAuth client registration is used.\ndocs: https://visor.vin/signin?from=%2Faccount%2Fapi&reason=not-authenticated\n"
source_yaml_url: https://artifacts.apis.io/visor-vin/authentication/visor-vin-authentication.yml
summary_line: 2 schemes
tags:
- Automotive
- Car Search
- Marketplace
- Data API
- Vehicle Listings
---
