---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: informatica-authentication-api-openapi.yml
  format: yaml
  label: Informatica Authentication API
  slug: informatica-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-authentication-api-openapi.yml
- filename: informatica-connections-api-openapi.yml
  format: yaml
  label: Informatica Connections API
  slug: informatica-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-connections-api-openapi.yml
- filename: informatica-jobs-api-openapi.yml
  format: yaml
  label: Informatica Jobs API
  slug: informatica-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-jobs-api-openapi.yml
- filename: informatica-mapping-tasks-api-openapi.yml
  format: yaml
  label: Informatica Mapping Tasks API
  slug: informatica-mapping-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-mapping-tasks-api-openapi.yml
- filename: informatica-mappings-api-openapi.yml
  format: yaml
  label: Informatica Mappings API
  slug: informatica-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-mappings-api-openapi.yml
- filename: informatica-schedules-api-openapi.yml
  format: yaml
  label: Informatica Schedules API
  slug: informatica-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-schedules-api-openapi.yml
- filename: informatica-job-api-openapi.yml
  format: yaml
  label: Informatica Job API
  slug: informatica-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-job-api-openapi.yml
- filename: informatica-profile-api-openapi.yml
  format: yaml
  label: Informatica Profile API
  slug: informatica-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-profile-api-openapi.yml
- filename: informatica-profile-results-api-openapi.yml
  format: yaml
  label: Informatica Profile Results API
  slug: informatica-profile-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-profile-results-api-openapi.yml
- filename: informatica-query-api-openapi.yml
  format: yaml
  label: Informatica Query API
  slug: informatica-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-query-api-openapi.yml
- filename: informatica-run-management-api-openapi.yml
  format: yaml
  label: Informatica Run Management API
  slug: informatica-run-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-run-management-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Informatica Authentication
name_suffix: Authentication
oauth_flows: []
overview: Informatica secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Informatica
provider_slug: informatica
scheme_count: 1
schemes:
- description: The REST API session ID returned by the login endpoint. Include this value in the icSessionId header for all authenticated requests. The session expires after 30 minutes of inactivity.
  in: header
  name: icSessionId
  parameter: icSessionId
  sources:
  - openapi/informatica-platform-rest-api-openapi.yml
  type: apiKey
slug: informatica-authentication
source_filename: informatica-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/informatica-platform-rest-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: icSessionId\n  type: apiKey\n  in: header\n  parameter: icSessionId\n  description: The REST API session ID returned by the login endpoint. Include this value in\n    the icSessionId header for all authenticated requests. The session expires after 30 minutes\n    of inactivity.\n  sources:\n  - openapi/informatica-platform-rest-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/informatica/authentication/informatica-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Address Verification
- B2B Gateway
- Cloud Services
- Data Governance
- Data Integration
- Data Profiling
- Data Quality
- Enterprise Software
- ETL
- IDMC
- IICS
- Master Data Management
- Reference Data Management
- Data Catalog
---
