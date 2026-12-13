---
anonymous_access: false
api_key_in: []
api_specs:
- filename: streetproof-com-alerts-api-openapi.yml
  format: yaml
  label: StreetProof Alerts API
  slug: streetproof-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-alerts-api-openapi.yml
- filename: streetproof-com-cities-api-openapi.yml
  format: yaml
  label: StreetProof Cities API
  slug: streetproof-com-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-cities-api-openapi.yml
- filename: streetproof-com-city-api-openapi.yml
  format: yaml
  label: StreetProof City API
  slug: streetproof-com-city-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-city-api-openapi.yml
- filename: streetproof-com-coverage-status-api-openapi.yml
  format: yaml
  label: StreetProof Coverage Status API
  slug: streetproof-com-coverage-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-coverage-status-api-openapi.yml
- filename: streetproof-com-entity-api-openapi.yml
  format: yaml
  label: StreetProof Entity API
  slug: streetproof-com-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-entity-api-openapi.yml
- filename: streetproof-com-explorer-csv-api-openapi.yml
  format: yaml
  label: StreetProof Explorer.csv API
  slug: streetproof-com-explorer-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-explorer-csv-api-openapi.yml
- filename: streetproof-com-ledger-checkpoints-api-openapi.yml
  format: yaml
  label: StreetProof Ledger Checkpoints API
  slug: streetproof-com-ledger-checkpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-ledger-checkpoints-api-openapi.yml
- filename: streetproof-com-locations-api-openapi.yml
  format: yaml
  label: StreetProof Locations API
  slug: streetproof-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-locations-api-openapi.yml
- filename: streetproof-com-machine-activity-api-openapi.yml
  format: yaml
  label: StreetProof Machine Activity API
  slug: streetproof-com-machine-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-machine-activity-api-openapi.yml
- filename: streetproof-com-methodology-api-openapi.yml
  format: yaml
  label: StreetProof Methodology API
  slug: streetproof-com-methodology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-methodology-api-openapi.yml
- filename: streetproof-com-observations-api-openapi.yml
  format: yaml
  label: StreetProof Observations API
  slug: streetproof-com-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-observations-api-openapi.yml
- filename: streetproof-com-partner-api-openapi.yml
  format: yaml
  label: StreetProof Partner API
  slug: streetproof-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-partner-api-openapi.yml
- filename: streetproof-com-presence-score-api-openapi.yml
  format: yaml
  label: StreetProof Presence Score API
  slug: streetproof-com-presence-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-presence-score-api-openapi.yml
- filename: streetproof-com-pulse-api-openapi.yml
  format: yaml
  label: StreetProof Pulse API
  slug: streetproof-com-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-pulse-api-openapi.yml
- filename: streetproof-com-search-ai-readiness-api-openapi.yml
  format: yaml
  label: StreetProof Search Ai Readiness API
  slug: streetproof-com-search-ai-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-search-ai-readiness-api-openapi.yml
- filename: streetproof-com-search-api-openapi.yml
  format: yaml
  label: StreetProof Search API
  slug: streetproof-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-search-api-openapi.yml
- filename: streetproof-com-status-api-openapi.yml
  format: yaml
  label: StreetProof Status API
  slug: streetproof-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-status-api-openapi.yml
- filename: streetproof-com-taxonomy-api-openapi.yml
  format: yaml
  label: StreetProof Taxonomy API
  slug: streetproof-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-taxonomy-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: StreetProof Authentication
name_suffix: Authentication
oauth_flows: []
overview: StreetProof secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: StreetProof
provider_slug: streetproof-com
scheme_count: 1
schemes:
- bearerFormat: StreetProof API key
  name: ApiKeyAuth
  scheme: bearer
  sources:
  - openapi/streetproof-com-openapi.json
  type: http
slug: streetproof-com-authentication
source_filename: streetproof-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/streetproof-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKeyAuth\n  type: http\n  scheme: bearer\n  bearerFormat: StreetProof API key\n  sources:\n  - openapi/streetproof-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/streetproof-com/authentication/streetproof-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Data
- Search
- Artificial Intelligence
- Business
---
