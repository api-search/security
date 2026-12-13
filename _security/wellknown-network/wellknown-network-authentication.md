---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wellknown-network-discovery-api-openapi.yml
  format: yaml
  label: Wellknown Discovery API
  slug: wellknown-network-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellknown-network/openapi/wellknown-network-discovery-api-openapi.yml
- filename: wellknown-network-records-api-openapi.yml
  format: yaml
  label: Wellknown Records API
  slug: wellknown-network-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellknown-network/openapi/wellknown-network-records-api-openapi.yml
auth_types: []
description: Authentication methods for Wellknown
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Wellknown Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wellknown declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Wellknown
provider_slug: wellknown-network
scheme_count: 1
schemes:
- evidence: No authentication is required either way; anonymous rate limits apply per IP. A wk_live_ key raises them — set it as WELLKNOWN_API_KEY for the package, or send it as a bearer token when connecting directly.
  header: Authorization
  how_to_obtain: Set WELLKNOWN_API_KEY environment variable for the package, or send the key as a bearer token in the Authorization header when connecting directly.
  location: header
  name: Bearer token
  type: http-bearer
slug: wellknown-network-authentication
source_filename: wellknown-network-authentication.yml
source_heading: Authentication Profile
source_url: https://wellknown.network/docs
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://wellknown.network/docs\nsources:\n- https://wellknown.network/docs\n- https://wellknown.network/docs/mcp\ndescription: Authentication methods for Wellknown\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: No authentication is required either way; anonymous rate limits apply per IP. A wk_live_ key raises them — set it as WELLKNOWN_API_KEY\n    for the package, or send it as a bearer token when connecting directly.\n  location: header\n  header: Authorization\n  how_to_obtain: Set WELLKNOWN_API_KEY environment variable for the package, or send the key as a bearer token in the Authorization header when\n    connecting directly.\ndocs: https://wellknown.network/docs\n"
source_yaml_url: https://artifacts.apis.io/wellknown-network/authentication/wellknown-network-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Index
- Agents
- MCP
- Platform
---
