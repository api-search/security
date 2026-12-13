---
anonymous_access: false
api_key_in: []
api_specs:
- filename: paradedb-openapi-json-api-openapi.yml
  format: yaml
  label: ParadeDB Cloud API - Specification
  slug: paradedb-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradedb/openapi/paradedb-openapi-json-api-openapi.yml
- filename: paradedb-openapi-yaml-api-openapi.yml
  format: yaml
  label: ParadeDB Cloud API - Specification (YAML)
  slug: paradedb-openapi-yaml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradedb/openapi/paradedb-openapi-yaml-api-openapi.yml
- filename: paradedb-organizations-api-openapi.yml
  format: yaml
  label: ParadeDB Cloud Organizations API
  slug: paradedb-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradedb/openapi/paradedb-organizations-api-openapi.yml
- filename: paradedb-whoami-api-openapi.yml
  format: yaml
  label: ParadeDB Cloud Whoami API
  slug: paradedb-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradedb/openapi/paradedb-whoami-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ParadeDB Authentication
name_suffix: Authentication
oauth_flows: []
overview: ParadeDB secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ParadeDB
provider_slug: paradedb
scheme_count: 1
schemes:
- description: An active organization API key, prefixed with pdb_key_.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/paradedb-openapi.json
  type: http
slug: paradedb-authentication
source_filename: paradedb-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: derived\nsource: openapi/paradedb-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: An active organization API key, prefixed with pdb_key_.\n  sources:\n  - openapi/paradedb-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/paradedb/authentication/paradedb-authentication.yml
summary_line: http · 1 scheme
tags:
- Search
- Full-Text Search
- Vector Search
- Analytics
- PostgreSQL
- Database
- Elasticsearch Alternative
- Cloud
---
