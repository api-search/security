---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: lancedb-materializedview-api-openapi.yml
  format: yaml
  label: LanceDB MaterializedView API
  slug: lancedb-materializedview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lancedb/openapi/lancedb-materializedview-api-openapi.yml
- filename: lancedb-namespace-api-openapi.yml
  format: yaml
  label: LanceDB Namespace API
  slug: lancedb-namespace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lancedb/openapi/lancedb-namespace-api-openapi.yml
- filename: lancedb-table-api-openapi.yml
  format: yaml
  label: LanceDB Table API
  slug: lancedb-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lancedb/openapi/lancedb-table-api-openapi.yml
- filename: lancedb-transaction-api-openapi.yml
  format: yaml
  label: LanceDB Transaction API
  slug: lancedb-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lancedb/openapi/lancedb-transaction-api-openapi.yml
- filename: lancedb-data-api-openapi.yml
  format: yaml
  label: LanceDB Data API
  slug: lancedb-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lancedb/openapi/lancedb-data-api-openapi.yml
- filename: lancedb-tables-api-openapi.yml
  format: yaml
  label: LanceDB Tables API
  slug: lancedb-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lancedb/openapi/lancedb-tables-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: LanceDB Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: LanceDB secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: LanceDB
provider_slug: lancedb
scheme_count: 3
schemes:
- flows:
  - flow: clientCredentials
    scopes: 0
    tokenUrl: /oauth/token
  name: OAuth2
  sources:
  - openapi/lance-namespace-openapi.yaml
  type: oauth2
- name: BearerAuth
  scheme: bearer
  sources:
  - openapi/lance-namespace-openapi.yaml
  type: http
- in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/lance-namespace-openapi.yaml
  type: apiKey
slug: lancedb-authentication
source_filename: lancedb-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/lance-namespace-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: /oauth/token\n    scopes: 0\n  sources:\n  - openapi/lance-namespace-openapi.yaml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/lance-namespace-openapi.yaml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/lance-namespace-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/lancedb/authentication/lancedb-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Vector Search
- Multi-Modal
- Lance Format
- Lakehouse
- RAG
- Agent Memory
- Open Source
- Embeddings
- Full-Text Search
- Hybrid Search
- Columnar Storage
- Arrow
- AI Infrastructure
---
