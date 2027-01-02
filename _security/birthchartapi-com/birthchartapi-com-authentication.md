---
anonymous_access: false
api_key_in: []
api_specs:
- filename: birthchartapi-com-composite-api-openapi.yml
  format: yaml
  label: Birth Chart API Composite API
  slug: birthchartapi-com-composite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-composite-api-openapi.yml
- filename: birthchartapi-com-natal-core-api-openapi.yml
  format: yaml
  label: Birth Chart API Natal core API
  slug: birthchartapi-com-natal-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-natal-core-api-openapi.yml
- filename: birthchartapi-com-natal-more-api-openapi.yml
  format: yaml
  label: Birth Chart API Natal, more API
  slug: birthchartapi-com-natal-more-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-natal-more-api-openapi.yml
- filename: birthchartapi-com-persona-api-openapi.yml
  format: yaml
  label: Birth Chart API Persona API
  slug: birthchartapi-com-persona-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-persona-api-openapi.yml
- filename: birthchartapi-com-places-api-openapi.yml
  format: yaml
  label: Birth Chart API Places API
  slug: birthchartapi-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-places-api-openapi.yml
- filename: birthchartapi-com-progressions-api-openapi.yml
  format: yaml
  label: Birth Chart API Progressions API
  slug: birthchartapi-com-progressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-progressions-api-openapi.yml
- filename: birthchartapi-com-returns-and-prenatal-api-openapi.yml
  format: yaml
  label: Birth Chart API Returns and prenatal API
  slug: birthchartapi-com-returns-and-prenatal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-returns-and-prenatal-api-openapi.yml
- filename: birthchartapi-com-synastry-and-compatibility-api-openapi.yml
  format: yaml
  label: Birth Chart API Synastry and compatibility API
  slug: birthchartapi-com-synastry-and-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-synastry-and-compatibility-api-openapi.yml
- filename: birthchartapi-com-transits-api-openapi.yml
  format: yaml
  label: Birth Chart API Transits API
  slug: birthchartapi-com-transits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-transits-api-openapi.yml
auth_types: []
description: Authentication is performed by sending a single API key as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Birth Chart API Authentication
name_suffix: Authentication
oauth_flows: []
overview: Birth Chart API declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Birth Chart API
provider_slug: birthchartapi-com
scheme_count: 1
schemes:
- evidence: 'Each call carries one secret: your API key, in the header.'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
slug: birthchartapi-com-authentication
source_filename: birthchartapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://birthchartapi.com/docs/authentication
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://birthchartapi.com/docs/authentication\nsources:\n- https://birthchartapi.com/docs/authentication\n- https://birthchartapi.com/signup\n- https://birthchartapi.com/docs/authentication.md\n- https://birthchartapi.com/docs/quickstart\ndescription: Authentication is performed by sending a single API key as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Each call carries one secret: your API key, in the header.'\n  location: header\n  header: Authorization\nnote: API keys are obtained by signing up for a free account (test keys start with bct_test_) or by requesting a sandbox key via POST https://birthchartapi.com/sandbox-keys,\n  which returns a token to use as the Bearer value.\ndocs: https://birthchartapi.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/birthchartapi-com/authentication/birthchartapi-com-authentication.yml
summary_line: 1 scheme
tags:
- Astrology
- Data
- JSON
- Western
---
