---
anonymous_access: true
api_key_in: []
api_specs:
- filename: forlab-io-analyze-api-openapi.yml
  format: yaml
  label: ForLab Geo API Analyze API
  slug: forlab-io-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-analyze-api-openapi.yml
- filename: forlab-io-capabilities-api-openapi.yml
  format: yaml
  label: ForLab Geo API Capabilities API
  slug: forlab-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-capabilities-api-openapi.yml
- filename: forlab-io-contains-api-openapi.yml
  format: yaml
  label: ForLab Geo API Contains API
  slug: forlab-io-contains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-contains-api-openapi.yml
- filename: forlab-io-countries-api-openapi.yml
  format: yaml
  label: ForLab Geo API Countries API
  slug: forlab-io-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-countries-api-openapi.yml
- filename: forlab-io-format-api-openapi.yml
  format: yaml
  label: ForLab Geo API Format API
  slug: forlab-io-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-format-api-openapi.yml
- filename: forlab-io-ip-api-openapi.yml
  format: yaml
  label: ForLab Geo API Ip API
  slug: forlab-io-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-ip-api-openapi.yml
- filename: forlab-io-meta-api-openapi.yml
  format: yaml
  label: ForLab Geo API Meta API
  slug: forlab-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-meta-api-openapi.yml
- filename: forlab-io-nearby-api-openapi.yml
  format: yaml
  label: ForLab Geo API Nearby API
  slug: forlab-io-nearby-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-nearby-api-openapi.yml
- filename: forlab-io-phone-api-openapi.yml
  format: yaml
  label: ForLab Geo API Phone API
  slug: forlab-io-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-phone-api-openapi.yml
- filename: forlab-io-places-api-openapi.yml
  format: yaml
  label: ForLab Geo API Places API
  slug: forlab-io-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-places-api-openapi.yml
- filename: forlab-io-postal-api-openapi.yml
  format: yaml
  label: ForLab Geo API Postal API
  slug: forlab-io-postal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-postal-api-openapi.yml
- filename: forlab-io-timezone-api-openapi.yml
  format: yaml
  label: ForLab Geo API Timezone API
  slug: forlab-io-timezone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-timezone-api-openapi.yml
- filename: forlab-io-health-api-openapi.yml
  format: yaml
  label: ForLab Geo API Health API
  slug: forlab-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-health-api-openapi.yml
- filename: forlab-io-openapi-json-api-openapi.yml
  format: yaml
  label: ForLab Geo API Openapi.json API
  slug: forlab-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-openapi-json-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ForLab Geo API Authentication
name_suffix: Authentication
oauth_flows: []
overview: ForLab Geo API secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ForLab Geo API
provider_slug: forlab-io
scheme_count: 2
schemes:
- applies_to: Geo API (https://api.forlab.io/geo/v1) and its MCP server (https://api.forlab.io/geo/mcp)
  header: 'Authorization: Bearer <key>'
  key_issuance: 'Request a key at api@forlab.io, or use it pay-per-use on Apify: https://apify.com/forlab/geo-reference.'
  name: bearer
  note: 'Every Geo route works without a key within a daily free quota (operations declare security [{}, {bearer: []}]); the key raises volume. The docs page says to enter the key as the Bearer token in the try-it reference and to add an Authorization Bearer header to the MCP client config.'
  scheme: bearer
  sources:
  - openapi/forlab-io-geo-openapi.yml
  - https://api.forlab.io/llms.txt
  type: http
- applies_to: Formatter API
  name: none
  note: The Formatter spec declares no securitySchemes. Its 401 codes (AI_KEY_REQUIRED, AI_KEY_REJECTED) concern the caller's OpenRouter key for the optional AI pass, and demo deployments require a Cloudflare Turnstile token for AI requests (spec info.description).
  sources:
  - openapi/forlab-io-formatter-openapi.yml
  type: none
slug: forlab-io-authentication
source_filename: forlab-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://api.forlab.io/llms.txt\ndocs: https://api.forlab.io/docs/geo\nsummary:\n  types:\n  - http\n  anonymous_access: true\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <key>'\n  applies_to: Geo API (https://api.forlab.io/geo/v1) and its MCP server (https://api.forlab.io/geo/mcp)\n  sources:\n  - openapi/forlab-io-geo-openapi.yml\n  - https://api.forlab.io/llms.txt\n  key_issuance: \"Request a key at api@forlab.io, or use it pay-per-use on Apify: https://apify.com/forlab/geo-reference.\"\n  note: 'Every Geo route works without a key within a daily free quota (operations declare security [{}, {bearer: []}]); the key raises volume. The docs page says to enter the key as the Bearer token in the try-it reference and to add an Authorization Bearer header to the MCP client config.'\n- name: none\n  type: none\n  applies_to: Formatter API\n  sources:\n  - openapi/forlab-io-formatter-openapi.yml\n\
  \  note: 'The Formatter spec declares no securitySchemes. Its 401 codes (AI_KEY_REQUIRED, AI_KEY_REJECTED) concern the caller''s OpenRouter key for the optional AI pass, and demo deployments require a Cloudflare Turnstile token for AI requests (spec info.description).'\n"
source_yaml_url: https://artifacts.apis.io/forlab-io/authentication/forlab-io-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Geocoding
- Geospatial
- Boundaries
- Time Zones
- Postal Codes
- Reference Data
- MCP
---
