---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rateapi-dev-admin-api-openapi.yml
  format: yaml
  label: RateAPI Admin API
  slug: rateapi-dev-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-admin-api-openapi.yml
- filename: rateapi-dev-api-key-management-api-openapi.yml
  format: yaml
  label: RateAPI API Key Management API
  slug: rateapi-dev-api-key-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-api-key-management-api-openapi.yml
- filename: rateapi-dev-data-analytics-api-openapi.yml
  format: yaml
  label: RateAPI Data & Analytics API
  slug: rateapi-dev-data-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-data-analytics-api-openapi.yml
- filename: rateapi-dev-decision-monitors-api-openapi.yml
  format: yaml
  label: RateAPI Decision Monitors API
  slug: rateapi-dev-decision-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-decision-monitors-api-openapi.yml
- filename: rateapi-dev-metadata-api-openapi.yml
  format: yaml
  label: RateAPI Metadata API
  slug: rateapi-dev-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-metadata-api-openapi.yml
- filename: rateapi-dev-monitors-api-openapi.yml
  format: yaml
  label: RateAPI Monitors API
  slug: rateapi-dev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-monitors-api-openapi.yml
- filename: rateapi-dev-primary-decisions-api-openapi.yml
  format: yaml
  label: RateAPI Primary - Decisions API
  slug: rateapi-dev-primary-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-primary-decisions-api-openapi.yml
- filename: rateapi-dev-rates-api-openapi.yml
  format: yaml
  label: RateAPI Rates API
  slug: rateapi-dev-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-rates-api-openapi.yml
- filename: rateapi-dev-reference-data-api-openapi.yml
  format: yaml
  label: RateAPI Reference Data API
  slug: rateapi-dev-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-reference-data-api-openapi.yml
auth_types: []
description: Authentication schemes for RateAPI
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RateAPI Authentication
name_suffix: Authentication
oauth_flows: []
overview: RateAPI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: RateAPI
provider_slug: rateapi-dev
scheme_count: 1
schemes:
- evidence: 'rateAPI supports exactly one credential type for the REST API and the MCP server: an opaque bearer API key with the prefix `rk_`.'
  header: Authorization
  how_to_obtain: Register via POST https://api.rateapi.dev/keys with an email address to receive an opaque key prefixed rk_
  location: header
  name: Bearer
  type: http-bearer
slug: rateapi-dev-authentication
source_filename: rateapi-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://rateapi.dev/api-key
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rateapi.dev/api-key\nsources:\n- https://rateapi.dev/api-key\n- https://rateapi.dev/auth.md\n- https://rateapi.dev/agents\ndescription: Authentication schemes for RateAPI\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'rateAPI supports exactly one credential type for the REST API and the MCP server: an opaque bearer API key with the prefix `rk_`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Register via POST https://api.rateapi.dev/keys with an email address to receive an opaque key prefixed rk_\nnote: No OAuth2 flows are implemented.\ndocs: https://rateapi.dev/api-key\n"
source_yaml_url: https://artifacts.apis.io/rateapi-dev/authentication/rateapi-dev-authentication.yml
summary_line: 1 scheme
tags:
- Lending
- Deposits
- Credit Union
- Rate Data
---
