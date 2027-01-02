---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ballotwatch-io-bills-api-openapi.yml
  format: yaml
  label: BallotWatch Bills API
  slug: ballotwatch-io-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballotwatch-io/openapi/ballotwatch-io-bills-api-openapi.yml
- filename: ballotwatch-io-datasets-api-openapi.yml
  format: yaml
  label: BallotWatch Datasets API
  slug: ballotwatch-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballotwatch-io/openapi/ballotwatch-io-datasets-api-openapi.yml
- filename: ballotwatch-io-floor-api-openapi.yml
  format: yaml
  label: BallotWatch Floor API
  slug: ballotwatch-io-floor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballotwatch-io/openapi/ballotwatch-io-floor-api-openapi.yml
- filename: ballotwatch-io-members-api-openapi.yml
  format: yaml
  label: BallotWatch Members API
  slug: ballotwatch-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballotwatch-io/openapi/ballotwatch-io-members-api-openapi.yml
- filename: ballotwatch-io-search-api-openapi.yml
  format: yaml
  label: BallotWatch Search API
  slug: ballotwatch-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballotwatch-io/openapi/ballotwatch-io-search-api-openapi.yml
- filename: ballotwatch-io-stats-api-openapi.yml
  format: yaml
  label: BallotWatch Stats API
  slug: ballotwatch-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballotwatch-io/openapi/ballotwatch-io-stats-api-openapi.yml
- filename: ballotwatch-io-votes-api-openapi.yml
  format: yaml
  label: BallotWatch Votes API
  slug: ballotwatch-io-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballotwatch-io/openapi/ballotwatch-io-votes-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: BallotWatch Authentication
name_suffix: Authentication
oauth_flows: []
overview: BallotWatch secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: BallotWatch
provider_slug: ballotwatch-io
scheme_count: 1
schemes:
- description: Optional. Free keys start with bw_live_ and raise rate limits.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/ballotwatch-io-openapi.yml
  type: http
slug: ballotwatch-io-authentication
source_filename: ballotwatch-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/ballotwatch-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Optional. Free keys start with bw_live_ and raise rate limits.\n  sources:\n  - openapi/ballotwatch-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/ballotwatch-io/authentication/ballotwatch-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Civic Tech
- Government
- Congress
- Elections
- Open Data
- Legislation
- MCP
---
