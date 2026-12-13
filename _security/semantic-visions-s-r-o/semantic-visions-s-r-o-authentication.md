---
anonymous_access: false
api_key_in: []
api_specs:
- filename: semantic-visions-s-r-o-insights-entities-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Insights - Entities API
  slug: semantic-visions-s-r-o-insights-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-insights-entities-api-openapi.yml
- filename: semantic-visions-s-r-o-insights-entities-details-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Insights - Entities Details API
  slug: semantic-visions-s-r-o-insights-entities-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-insights-entities-details-api-openapi.yml
- filename: semantic-visions-s-r-o-insights-enumerations-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Insights - Enumerations API
  slug: semantic-visions-s-r-o-insights-enumerations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-insights-enumerations-api-openapi.yml
- filename: semantic-visions-s-r-o-insights-search-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Insights - Search API
  slug: semantic-visions-s-r-o-insights-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-insights-search-api-openapi.yml
- filename: semantic-visions-s-r-o-watchlists-projects-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Watchlists - Projects API
  slug: semantic-visions-s-r-o-watchlists-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-watchlists-projects-api-openapi.yml
- filename: semantic-visions-s-r-o-watchlists-requests-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Watchlists - Requests API
  slug: semantic-visions-s-r-o-watchlists-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-watchlists-requests-api-openapi.yml
- filename: semantic-visions-s-r-o-watchlists-results-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Watchlists - Results API
  slug: semantic-visions-s-r-o-watchlists-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-watchlists-results-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Semantic Visions s.r.o Authentication
name_suffix: Authentication
oauth_flows:
- password
overview: Semantic Visions s.r.o secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the password flow(s).
provider_name: Semantic Visions s.r.o
provider_slug: semantic-visions-s-r-o
scheme_count: 2
schemes:
- description: Paste a JWT access token obtained from `POST /token`.
  name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/semantic-visions-s-r-o-openapi.yml
  type: http
- description: Sign in with your API username and password; the token is retrieved and used automatically.
  flows:
  - flow: password
    scopes: 0
    tokenUrl: https://api.semantic-visions.com/token
  name: OAuth2Password
  sources:
  - openapi/semantic-visions-s-r-o-openapi.yml
  type: oauth2
slug: semantic-visions-s-r-o-authentication
source_filename: semantic-visions-s-r-o-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: derived\nsource: openapi/semantic-visions-s-r-o-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - password\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  description: Paste a JWT access token obtained from `POST /token`.\n  sources:\n  - openapi/semantic-visions-s-r-o-openapi.yml\n- name: OAuth2Password\n  type: oauth2\n  flows:\n  - flow: password\n    tokenUrl: https://api.semantic-visions.com/token\n    scopes: 0\n  description: Sign in with your API username and password; the token is retrieved and used\n    automatically.\n  sources:\n  - openapi/semantic-visions-s-r-o-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/semantic-visions-s-r-o/authentication/semantic-visions-s-r-o-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Risk Intelligence
- Open Source Intelligence
- Supply Chain Mapping
- AML/KYC
- Market Intelligence
- Compliance
---
