---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zetaris-auth-api-openapi.yml
  format: yaml
  label: Zetaris Auth API
  slug: zetaris-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-auth-api-openapi.yml
- filename: zetaris-datacatalog-api-openapi.yml
  format: yaml
  label: Zetaris Data Catalog API
  slug: zetaris-datacatalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-datacatalog-api-openapi.yml
- filename: zetaris-datamart-api-openapi.yml
  format: yaml
  label: Zetaris Data Mart API
  slug: zetaris-datamart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-datamart-api-openapi.yml
- filename: zetaris-db-query-api-openapi.yml
  format: yaml
  label: Zetaris DB Query API
  slug: zetaris-db-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-db-query-api-openapi.yml
- filename: zetaris-lightningdatabase-api-openapi.yml
  format: yaml
  label: Zetaris Lightning Database API
  slug: zetaris-lightningdatabase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-lightningdatabase-api-openapi.yml
- filename: zetaris-pipeline-api-openapi.yml
  format: yaml
  label: Zetaris Pipeline API
  slug: zetaris-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-pipeline-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Zetaris Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zetaris secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Zetaris
provider_slug: zetaris
scheme_count: 2
schemes:
- description: Authenticate with username/password
  name: httpAuth
  scheme: basic
  sources:
  - openapi/zetaris-openapi.yml
  type: http
- description: JWT Authentication via Bearer token
  name: httpAuth1
  scheme: bearer
  sources:
  - openapi/zetaris-openapi.yml
  type: http
slug: zetaris-authentication
source_filename: zetaris-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: searched\nsource: https://kbase.zetaris.com/knowledge/accessing-zetaris-using-api\nsummary:\n  types:\n  - http\nschemes:\n- name: httpAuth\n  type: http\n  scheme: basic\n  description: Authenticate with username/password\n  sources:\n  - openapi/zetaris-openapi.yml\n- name: httpAuth1\n  type: http\n  scheme: bearer\n  description: JWT Authentication via Bearer token\n  sources:\n  - openapi/zetaris-openapi.yml\nflow:\n  login: GET /api/v1.0/auth/login with Basic Auth (username/password) plus X-Request-ID\n    and X-Org-ID headers returns {idToken, refreshToken}\n  refresh: GET /api/v1.0/auth/refresh regenerates the idToken from the refreshToken\n  api_key: For all APIs beyond login, send the Zetaris API Key (generated in the Zetaris\n    Console) as a Bearer token; \"Both Bearer API Key and required headers must be\n    present\"\n  key_lifetime: The API token generator issues permanent or temporary tokens (time-managed\n    keys); no specific\
  \ expiry duration is published\n  required_headers:\n  - X-Request-ID\n  - X-Org-ID\ndocs: https://kbase.zetaris.com/knowledge/accessing-zetaris-using-api\nrelated_docs:\n- https://kbase.zetaris.com/knowledge/rest-api\n- https://kbase.zetaris.com/knowledge/time-managed-keys-for-the-zetaris-api\n"
source_yaml_url: https://artifacts.apis.io/zetaris/authentication/zetaris-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Data Virtualization
- Data Analytics
- Artificial Intelligence
- Data Lakehouse
- Data Governance
- Query Federation
---
