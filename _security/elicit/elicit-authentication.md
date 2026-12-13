---
anonymous_access: false
api_key_in: []
api_specs:
- filename: elicit-library-api-openapi.yml
  format: yaml
  label: Elicit Library API
  slug: elicit-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-library-api-openapi.yml
- filename: elicit-projects-api-openapi.yml
  format: yaml
  label: Elicit Projects API
  slug: elicit-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-projects-api-openapi.yml
- filename: elicit-reports-api-openapi.yml
  format: yaml
  label: Elicit Reports API
  slug: elicit-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-reports-api-openapi.yml
- filename: elicit-research-agent-api-openapi.yml
  format: yaml
  label: Elicit Research Agent API
  slug: elicit-research-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-research-agent-api-openapi.yml
- filename: elicit-routines-api-openapi.yml
  format: yaml
  label: Elicit Routines API
  slug: elicit-routines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-routines-api-openapi.yml
- filename: elicit-search-api-openapi.yml
  format: yaml
  label: Elicit Search API
  slug: elicit-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-search-api-openapi.yml
- filename: elicit-sessions-api-openapi.yml
  format: yaml
  label: Elicit Sessions API
  slug: elicit-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-sessions-api-openapi.yml
- filename: elicit-systematic-reviews-api-openapi.yml
  format: yaml
  label: Elicit Systematic Reviews API
  slug: elicit-systematic-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-systematic-reviews-api-openapi.yml
- filename: elicit-usage-api-openapi.yml
  format: yaml
  label: Elicit Usage API
  slug: elicit-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-usage-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Elicit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Elicit secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Elicit
provider_slug: elicit
scheme_count: 1
schemes:
- description: API key obtained from your Elicit account settings page. Keys use the format `elk_live_...`.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/elicit-openapi.json
  type: http
slug: elicit-authentication
source_filename: elicit-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/elicit-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: API key obtained from your Elicit account settings page. Keys use the format\n    `elk_live_...`.\n  sources:\n  - openapi/elicit-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/elicit/authentication/elicit-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Research
- Automation
- Literature Review
- Data Extraction
---
