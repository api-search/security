---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sorce-jobs-api-openapi.yml
  format: yaml
  label: Sorce Jobs API
  slug: sorce-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorce/openapi/sorce-jobs-api-openapi.yml
- filename: sorce-locations-api-openapi.yml
  format: yaml
  label: Sorce Locations API
  slug: sorce-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorce/openapi/sorce-locations-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sorce Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sorce secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Sorce
provider_slug: sorce
scheme_count: 1
schemes:
- binding: Partner keys are bound to exactly one company when issued; requests for another company's jobs return 404.
  description: Partner key (`sk_ext_…`) bound to your company.
  format: 'Authorization: Bearer sk_ext_...'
  header: Authorization
  issuance: Keys are issued by the Sorce team (employers@sorce.jobs); shown once at issuance and stored hashed; a lost key cannot be recovered, only reissued and the old one revoked.
  key_prefix: sk_ext_
  name: bearerAuth
  scheme: bearer
  self_service: false
  sources:
  - openapi/sorce-openapi.yml
  - https://docs.sorce.jobs/authentication
  type: http
slug: sorce-authentication
source_filename: sorce-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.sorce.jobs/authentication\ndocs: https://docs.sorce.jobs/authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer sk_ext_...'\n  key_prefix: sk_ext_\n  description: Partner key (`sk_ext_…`) bound to your company.\n  binding: Partner keys are bound to exactly one company when issued; requests for another company's jobs return 404.\n  issuance: Keys are issued by the Sorce team (employers@sorce.jobs); shown once at issuance and stored hashed; a lost key cannot be recovered, only reissued and the old one revoked.\n  self_service: false\n  sources:\n  - openapi/sorce-openapi.yml\n  - https://docs.sorce.jobs/authentication\nfailure:\n  status: 401\n  code: INVALID_SERVICE_KEY\n  message: Invalid service key.\n  note: A missing, malformed, unknown, or revoked key always returns the same response.\n"
source_yaml_url: https://artifacts.apis.io/sorce/authentication/sorce-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Job
- Recruiting
- Hiring
- Job Search
- Artificial Intelligence
- Job Postings
---
