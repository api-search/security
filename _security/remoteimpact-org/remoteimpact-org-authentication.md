---
anonymous_access: false
api_key_in: []
api_specs:
- filename: remoteimpact-org-areas-api-openapi.yml
  format: yaml
  label: Remote Impact Areas API
  slug: remoteimpact-org-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remoteimpact-org/openapi/remoteimpact-org-areas-api-openapi.yml
- filename: remoteimpact-org-jobs-api-openapi.yml
  format: yaml
  label: Remote Impact Jobs API
  slug: remoteimpact-org-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remoteimpact-org/openapi/remoteimpact-org-jobs-api-openapi.yml
- filename: remoteimpact-org-keys-api-openapi.yml
  format: yaml
  label: Remote Impact Keys API
  slug: remoteimpact-org-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remoteimpact-org/openapi/remoteimpact-org-keys-api-openapi.yml
- filename: remoteimpact-org-organizations-api-openapi.yml
  format: yaml
  label: Remote Impact Organizations API
  slug: remoteimpact-org-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remoteimpact-org/openapi/remoteimpact-org-organizations-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Remote Impact Authentication
name_suffix: Authentication
oauth_flows: []
overview: Remote Impact secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Remote Impact
provider_slug: remoteimpact-org
scheme_count: 1
schemes:
- description: Optional; raises limits.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/remoteimpact-org-openapi.yml
  type: http
slug: remoteimpact-org-authentication
source_filename: remoteimpact-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/remoteimpact-org-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: Optional; raises limits.\n  sources:\n  - openapi/remoteimpact-org-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/remoteimpact-org/authentication/remoteimpact-org-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Remote Jobs
- Social Impact
- Job Matching
- Career Platform
---
