---
anonymous_access: false
api_key_in: []
api_specs:
- filename: produktly-com-api-openapi.json
  format: json
  label: Produktly API API
  slug: produktly-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/produktly-com/openapi/_original/produktly-com-api-openapi.json
auth_types: []
description: Produktly API authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Produktly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Produktly declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Produktly
provider_slug: produktly-com
scheme_count: 1
schemes:
- evidence: 'The Produktly REST API and the MCP server authenticate the same way: an API key sent as a Bearer token.'
  header: Authorization
  how_to_obtain: Sign in to Produktly and open Settings → API keys, give the key a name and select Generate new private key.
  location: header
  name: API Key Bearer
  scopes:
  - read
  - write
  - publish
  type: http-bearer
slug: produktly-com-authentication
source_filename: produktly-com-authentication.yml
source_heading: Authentication Profile
source_url: https://produktly.com/docs/docs/api/authentication
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://produktly.com/docs/docs/api/authentication\nsources:\n- https://produktly.com/docs/docs/api/authentication\n- https://produktly.com/solutions/user-onboarding-software-for-saas\n- https://produktly.com/onboarding-for-lovable\n- https://produktly.com/research/saas-onboarding-benchmarks-2026\ndescription: Produktly API authentication\nschemes:\n- type: http-bearer\n  name: API Key Bearer\n  evidence: 'The Produktly REST API and the MCP server authenticate the same way: an API key sent as a Bearer token.'\n  location: header\n  header: Authorization\n  scopes:\n  - read\n  - write\n  - publish\n  how_to_obtain: Sign in to Produktly and open Settings → API keys, give the key a name and select Generate new private key.\nnote: No other authentication schemes are documented on the provided pages.\ndocs: https://produktly.com/docs/docs/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/produktly-com/authentication/produktly-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Software-as-a-Service
- Digital Adoption
- Product-Led Growth
- Helsinki
---
