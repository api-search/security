---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: invariant-ai-com-air-permits-api-openapi.yml
  format: yaml
  label: Isotach AI Air Permits API
  slug: invariant-ai-com-air-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-air-permits-api-openapi.yml
- filename: invariant-ai-com-cre-api-openapi.yml
  format: yaml
  label: Isotach AI Commercial Real Estate API
  slug: invariant-ai-com-cre-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-cre-api-openapi.yml
- filename: invariant-ai-com-data-centers-api-openapi.yml
  format: yaml
  label: Isotach AI Data Centers API
  slug: invariant-ai-com-data-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-data-centers-api-openapi.yml
- filename: invariant-ai-com-geocode-api-openapi.yml
  format: yaml
  label: Isotach AI Geocode API
  slug: invariant-ai-com-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-geocode-api-openapi.yml
- filename: invariant-ai-com-health-api-openapi.yml
  format: yaml
  label: Isotach AI Health API
  slug: invariant-ai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-health-api-openapi.yml
- filename: invariant-ai-com-imagery-api-openapi.yml
  format: yaml
  label: Isotach AI Imagery API
  slug: invariant-ai-com-imagery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-imagery-api-openapi.yml
- filename: invariant-ai-com-keys-api-openapi.yml
  format: yaml
  label: Isotach AI Keys API
  slug: invariant-ai-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-keys-api-openapi.yml
- filename: invariant-ai-com-lookup-api-openapi.yml
  format: yaml
  label: Isotach AI Lookup API
  slug: invariant-ai-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-lookup-api-openapi.yml
- filename: invariant-ai-com-marine-api-openapi.yml
  format: yaml
  label: Isotach AI Marine API
  slug: invariant-ai-com-marine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-marine-api-openapi.yml
- filename: invariant-ai-com-mcp-api-openapi.yml
  format: yaml
  label: Isotach AI MCP API
  slug: invariant-ai-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-mcp-api-openapi.yml
- filename: invariant-ai-com-parcels-api-openapi.yml
  format: yaml
  label: Isotach AI Parcels API
  slug: invariant-ai-com-parcels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-parcels-api-openapi.yml
- filename: invariant-ai-com-permits-api-openapi.yml
  format: yaml
  label: Isotach AI Permits API
  slug: invariant-ai-com-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-permits-api-openapi.yml
- filename: invariant-ai-com-reach-api-openapi.yml
  format: yaml
  label: Isotach AI Reach API
  slug: invariant-ai-com-reach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-reach-api-openapi.yml
- filename: invariant-ai-com-requests-api-openapi.yml
  format: yaml
  label: Isotach AI Requests API
  slug: invariant-ai-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-requests-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Isotach AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Isotach AI secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Isotach AI
provider_slug: invariant-ai-com
scheme_count: 1
schemes:
- description: Your Isotach API key.
  in: header
  name: APIKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/invariant-ai-com-air-permits-api-openapi.yml
  - openapi/invariant-ai-com-cre-api-openapi.yml
  - openapi/invariant-ai-com-data-centers-api-openapi.yml
  - openapi/invariant-ai-com-geocode-api-openapi.yml
  - openapi/invariant-ai-com-health-api-openapi.yml
  - openapi/invariant-ai-com-imagery-api-openapi.yml
  - openapi/invariant-ai-com-keys-api-openapi.yml
  - openapi/invariant-ai-com-lookup-api-openapi.yml
  - openapi/invariant-ai-com-marine-api-openapi.yml
  - openapi/invariant-ai-com-mcp-api-openapi.yml
  - openapi/invariant-ai-com-parcels-api-openapi.yml
  - openapi/invariant-ai-com-permits-api-openapi.yml
  - openapi/invariant-ai-com-reach-api-openapi.yml
  - openapi/invariant-ai-com-requests-api-openapi.yml
  type: apiKey
slug: invariant-ai-com-authentication
source_filename: invariant-ai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/invariant-ai-com-air-permits-api-openapi.yml, openapi/invariant-ai-com-cre-api-openapi.yml,\n  openapi/invariant-ai-com-data-centers-api-openapi.yml, openapi/invariant-ai-com-geocode-api-openapi.yml,\n  openapi/invariant-ai-com-health-api-openapi.yml, openapi/invariant-ai-com-imagery-api-openapi.yml,\n  openapi/invariant-ai-com-keys-api-openapi.yml, openapi/invariant-ai-com-lookup-api-openapi.yml,\n  openapi/invariant-ai-com-marine-api-openapi.yml, openapi/invariant-ai-com-mcp-api-openapi.yml,\n  openapi/invariant-ai-com-parcels-api-openapi.yml, openapi/invariant-ai-com-permits-api-openapi.yml\n  ...\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Your Isotach API key.\n  sources:\n  - openapi/invariant-ai-com-air-permits-api-openapi.yml\n  - openapi/invariant-ai-com-cre-api-openapi.yml\n  - openapi/invariant-ai-com-data-centers-api-openapi.yml\n\
  \  - openapi/invariant-ai-com-geocode-api-openapi.yml\n  - openapi/invariant-ai-com-health-api-openapi.yml\n  - openapi/invariant-ai-com-imagery-api-openapi.yml\n  - openapi/invariant-ai-com-keys-api-openapi.yml\n  - openapi/invariant-ai-com-lookup-api-openapi.yml\n  - openapi/invariant-ai-com-marine-api-openapi.yml\n  - openapi/invariant-ai-com-mcp-api-openapi.yml\n  - openapi/invariant-ai-com-parcels-api-openapi.yml\n  - openapi/invariant-ai-com-permits-api-openapi.yml\n  - openapi/invariant-ai-com-reach-api-openapi.yml\n  - openapi/invariant-ai-com-requests-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/invariant-ai-com/authentication/invariant-ai-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Data
- Geospatial
- Infrastructure
- Real Estate
- Energy
- MCP
---
