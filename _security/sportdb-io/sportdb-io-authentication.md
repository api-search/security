---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sportdb-io-ai-agents-api-openapi.yml
  format: yaml
  label: sportdb.io AI agents API
  slug: sportdb-io-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-ai-agents-api-openapi.yml
- filename: sportdb-io-analytics-api-openapi.yml
  format: yaml
  label: sportdb.io Analytics API
  slug: sportdb-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-analytics-api-openapi.yml
- filename: sportdb-io-data-api-openapi.yml
  format: yaml
  label: sportdb.io Data API
  slug: sportdb-io-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-data-api-openapi.yml
- filename: sportdb-io-hierarchy-api-openapi.yml
  format: yaml
  label: sportdb.io Hierarchy API
  slug: sportdb-io-hierarchy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-hierarchy-api-openapi.yml
- filename: sportdb-io-matches-api-openapi.yml
  format: yaml
  label: sportdb.io Matches API
  slug: sportdb-io-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-matches-api-openapi.yml
- filename: sportdb-io-meta-api-openapi.yml
  format: yaml
  label: sportdb.io Meta API
  slug: sportdb-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-meta-api-openapi.yml
- filename: sportdb-io-odds-api-openapi.yml
  format: yaml
  label: sportdb.io Odds API
  slug: sportdb-io-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-odds-api-openapi.yml
- filename: sportdb-io-players-clubs-api-openapi.yml
  format: yaml
  label: sportdb.io Players & clubs API
  slug: sportdb-io-players-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-players-clubs-api-openapi.yml
- filename: sportdb-io-signals-api-openapi.yml
  format: yaml
  label: sportdb.io Signals API
  slug: sportdb-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-signals-api-openapi.yml
auth_types:
- apiKey
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: sportdb.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: sportdb.io secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: sportdb.io
provider_slug: sportdb-io
scheme_count: 1
schemes:
- evidence: 'Send the key in any of these ways (header is recommended): # Header (recommended) curl https://sportdb.io/v1/football/fixtures \ -H "X-API-Key: sdb_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxx"'
  header: X-API-Key
  how_to_obtain: Create an account and generate a key in your dashboard (or register first). Keys look like sdb_live_… and are shown once.
  location: header
  name: X-API-Key
  type: apiKey
slug: sportdb-io-authentication
source_filename: sportdb-io-authentication.yml
source_heading: Authentication Profile
source_url: https://sportdb.io/docs
source_yaml: "generated: '2026-12-31'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sportdb.io/docs\nsources:\n- https://sportdb.io/docs\ndescription: Authentication\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Send the key in any of these ways (header is recommended): # Header (recommended) curl https://sportdb.io/v1/football/fixtures \\\n    -H \"X-API-Key: sdb_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxx\"'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create an account and generate a key in your dashboard (or register first). Keys look like sdb_live_… and are shown once.\ndocs: https://sportdb.io/docs\nnote: 2 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/sportdb-io/authentication/sportdb-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Sports
- Data
- API
- Odds
---
