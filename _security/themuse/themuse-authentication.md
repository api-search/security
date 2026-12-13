---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: themuse-companies-api-openapi.yml
  format: yaml
  label: The Muse Companies API
  slug: themuse-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themuse/openapi/themuse-companies-api-openapi.yml
- filename: themuse-jobs-api-openapi.yml
  format: yaml
  label: The Muse Jobs API
  slug: themuse-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themuse/openapi/themuse-jobs-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: The Muse Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Muse secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: The Muse
provider_slug: themuse
scheme_count: 1
schemes:
- description: Optional API key passed as the `api_key` query parameter. Registering an application and supplying a key raises the hourly rate limit from 500 to 3,600 requests.
  in: query
  name: apiKeyQuery
  parameter: api_key
  sources:
  - openapi/themuse-companies-api-openapi.yml
  - openapi/themuse-jobs-api-openapi.yml
  type: apiKey
slug: themuse-authentication
source_filename: themuse-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: derived\nsource: openapi/themuse-companies-api-openapi.yml, openapi/themuse-jobs-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - query\nschemes:\n- name: apiKeyQuery\n  type: apiKey\n  in: query\n  parameter: api_key\n  description: Optional API key passed as the `api_key` query parameter. Registering an application\n    and supplying a key raises the hourly rate limit from 500 to 3,600 requests.\n  sources:\n  - openapi/themuse-companies-api-openapi.yml\n  - openapi/themuse-jobs-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/themuse/authentication/themuse-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Job Postings
- Job
- Careers
- Recruiting
- Employment
- Company Profiles
- Job Search
- Hiring
- Human Resources
---
