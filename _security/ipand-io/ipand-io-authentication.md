---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ipand-io-ai-traffic-google-api-openapi.yml
  format: yaml
  label: iPand AI traffic (Google) API
  slug: ipand-io-ai-traffic-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-ai-traffic-google-api-openapi.yml
- filename: ipand-io-brands-api-openapi.yml
  format: yaml
  label: iPand Brands API
  slug: ipand-io-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-brands-api-openapi.yml
- filename: ipand-io-market-api-openapi.yml
  format: yaml
  label: iPand Market API
  slug: ipand-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-market-api-openapi.yml
- filename: ipand-io-perception-api-openapi.yml
  format: yaml
  label: iPand Perception API
  slug: ipand-io-perception-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-perception-api-openapi.yml
- filename: ipand-io-prompts-api-openapi.yml
  format: yaml
  label: iPand Prompts API
  slug: ipand-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-prompts-api-openapi.yml
- filename: ipand-io-recommendations-and-tasks-api-openapi.yml
  format: yaml
  label: iPand Recommendations and tasks API
  slug: ipand-io-recommendations-and-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-recommendations-and-tasks-api-openapi.yml
- filename: ipand-io-sources-api-openapi.yml
  format: yaml
  label: iPand Sources API
  slug: ipand-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-sources-api-openapi.yml
- filename: ipand-io-technical-api-openapi.yml
  format: yaml
  label: iPand Technical API
  slug: ipand-io-technical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-technical-api-openapi.yml
- filename: ipand-io-visibility-api-openapi.yml
  format: yaml
  label: iPand Visibility API
  slug: ipand-io-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-visibility-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: iPand Authentication
name_suffix: Authentication
oauth_flows: []
overview: iPand secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: iPand
provider_slug: ipand-io
scheme_count: 1
schemes:
- bearerFormat: ipk_live_ followed by 52 characters
  description: API key of the organization, created in iPand (Settings › API).
  name: apiKey
  scheme: bearer
  sources:
  - openapi/ipand-io-openapi.yml
  type: http
slug: ipand-io-authentication
source_filename: ipand-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/ipand-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: ipk_live_ followed by 52 characters\n  description: API key of the organization, created in iPand (Settings › API).\n  sources:\n  - openapi/ipand-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/ipand-io/authentication/ipand-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- AI Visibility
- Generative Engine Optimization
- SEO
- Brand Monitoring
- Analytics
- MCP
---
