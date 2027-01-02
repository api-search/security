---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: pagerender-io-cache-api-openapi.yml
  format: yaml
  label: Pagerender Cache API
  slug: pagerender-io-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-cache-api-openapi.yml
- filename: pagerender-io-integrations-api-openapi.yml
  format: yaml
  label: Pagerender Integrations API
  slug: pagerender-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-integrations-api-openapi.yml
- filename: pagerender-io-public-api-openapi.yml
  format: yaml
  label: Pagerender Public API
  slug: pagerender-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-public-api-openapi.yml
- filename: pagerender-io-render-api-openapi.yml
  format: yaml
  label: Pagerender Render API
  slug: pagerender-io-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-render-api-openapi.yml
- filename: pagerender-io-reporting-api-openapi.yml
  format: yaml
  label: Pagerender Reporting API
  slug: pagerender-io-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-reporting-api-openapi.yml
- filename: pagerender-io-service-api-openapi.yml
  format: yaml
  label: Pagerender Service API
  slug: pagerender-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-service-api-openapi.yml
- filename: pagerender-io-tools-api-openapi.yml
  format: yaml
  label: Pagerender Tools API
  slug: pagerender-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-tools-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Pagerender Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pagerender secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Pagerender
provider_slug: pagerender-io
scheme_count: 2
schemes:
- description: An API token, created under Settings in the dashboard and shown once.
  in: header
  name: apiKeyAuth
  parameter: X-Pagerender-Token
  sources:
  - openapi/pagerender-io-openapi.yml
  type: apiKey
- bearerFormat: JWT
  description: A dashboard session token.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/pagerender-io-openapi.yml
  type: http
slug: pagerender-io-authentication
source_filename: pagerender-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/pagerender-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Pagerender-Token\n  description: An API token, created under Settings in the dashboard and shown once.\n  sources:\n  - openapi/pagerender-io-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: A dashboard session token.\n  sources:\n  - openapi/pagerender-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pagerender-io/authentication/pagerender-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Prerendering
- SEO
- AI Crawlers
- Web Rendering
- Indexing
- Caching
- MCP
---
