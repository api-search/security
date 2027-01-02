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
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: ParadeDB Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: ParadeDB secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: ParadeDB
provider_slug: paradedb
scheme_count: 2
schemes:
- description: An active organization API key, prefixed with pdb_key_.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/paradedb-openapi-json-api-openapi.yml
  - openapi/paradedb-openapi-yaml-api-openapi.yml
  - openapi/paradedb-organizations-api-openapi.yml
  - openapi/paradedb-whoami-api-openapi.yml
  type: http
- description: 'Request the API origin as the OAuth resource, without a trailing slash.

    Public clients must use PKCE. No custom scopes are required.'
  flows:
  - authorizationUrl: https://auth.paradedb.com/oauth2/authorize
    flow: authorizationCode
    scopes: 0
    tokenUrl: https://auth.paradedb.com/oauth2/token
  name: oauth2
  sources:
  - openapi/paradedb-openapi-json-api-openapi.yml
  - openapi/paradedb-openapi-yaml-api-openapi.yml
  - openapi/paradedb-organizations-api-openapi.yml
  - openapi/paradedb-whoami-api-openapi.yml
  type: oauth2
slug: paradedb-authentication
source_filename: paradedb-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/paradedb-openapi-json-api-openapi.yml, openapi/paradedb-openapi-yaml-api-openapi.yml,\n  openapi/paradedb-organizations-api-openapi.yml, openapi/paradedb-whoami-api-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: An active organization API key, prefixed with pdb_key_.\n  sources:\n  - openapi/paradedb-openapi-json-api-openapi.yml\n  - openapi/paradedb-openapi-yaml-api-openapi.yml\n  - openapi/paradedb-organizations-api-openapi.yml\n  - openapi/paradedb-whoami-api-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.paradedb.com/oauth2/authorize\n    tokenUrl: https://auth.paradedb.com/oauth2/token\n    scopes: 0\n  description: |-\n    Request the API origin as the OAuth resource, without a trailing slash.\n    Public clients must use\
  \ PKCE. No custom scopes are required.\n  sources:\n  - openapi/paradedb-openapi-json-api-openapi.yml\n  - openapi/paradedb-openapi-yaml-api-openapi.yml\n  - openapi/paradedb-organizations-api-openapi.yml\n  - openapi/paradedb-whoami-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/paradedb/authentication/paradedb-authentication.yml
summary_line: http/oauth2 · 2 schemes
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
