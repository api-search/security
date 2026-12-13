---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scrapa-app-batches-api-openapi.yml
  format: yaml
  label: Scrapa Batches API
  slug: scrapa-app-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-batches-api-openapi.yml
- filename: scrapa-app-map-api-openapi.yml
  format: yaml
  label: Scrapa Map API
  slug: scrapa-app-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-map-api-openapi.yml
- filename: scrapa-app-scrape-api-openapi.yml
  format: yaml
  label: Scrapa Scrape API
  slug: scrapa-app-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-scrape-api-openapi.yml
- filename: scrapa-app-search-api-openapi.yml
  format: yaml
  label: Scrapa Search API
  slug: scrapa-app-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-search-api-openapi.yml
- filename: scrapa-app-sessions-api-openapi.yml
  format: yaml
  label: Scrapa Sessions API
  slug: scrapa-app-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-sessions-api-openapi.yml
- filename: scrapa-app-usage-api-openapi.yml
  format: yaml
  label: Scrapa Usage API
  slug: scrapa-app-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-usage-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Scrapa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scrapa secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Scrapa
provider_slug: scrapa-app
scheme_count: 1
schemes:
- description: An `sc_` API key from the console.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/scrapa-app-openapi.json
  type: http
slug: scrapa-app-authentication
source_filename: scrapa-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/scrapa-app-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: An `sc_` API key from the console.\n  sources:\n  - openapi/scrapa-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/scrapa-app/authentication/scrapa-app-authentication.yml
summary_line: http · 1 scheme
tags:
- Web Scraping
- Automation
- Data Extraction
- Software-as-a-Service
---
