---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rolefig-com-companies-api-openapi.yml
  format: yaml
  label: Rolefig Companies API
  slug: rolefig-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rolefig-com/openapi/rolefig-com-companies-api-openapi.yml
- filename: rolefig-com-employer-api-openapi.yml
  format: yaml
  label: Rolefig Employer API
  slug: rolefig-com-employer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rolefig-com/openapi/rolefig-com-employer-api-openapi.yml
- filename: rolefig-com-me-api-openapi.yml
  format: yaml
  label: Rolefig Me API
  slug: rolefig-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rolefig-com/openapi/rolefig-com-me-api-openapi.yml
- filename: rolefig-com-openings-api-openapi.yml
  format: yaml
  label: Rolefig Openings API
  slug: rolefig-com-openings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rolefig-com/openapi/rolefig-com-openings-api-openapi.yml
- filename: rolefig-com-publisher-api-openapi.yml
  format: yaml
  label: Rolefig Publisher API
  slug: rolefig-com-publisher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rolefig-com/openapi/rolefig-com-publisher-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Rolefig Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rolefig secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Rolefig
provider_slug: rolefig-com
scheme_count: 1
schemes:
- bearerFormat: jpme_<random-token>
  description: Personal access token for the candidate's own account, issued and revoked on the account page. Read-only or read and write; expires within one year. Never embed in browser JavaScript.
  name: candidateToken
  scheme: bearer
  sources:
  - openapi/rolefig-com-openapi.yml
  type: http
slug: rolefig-com-authentication
source_filename: rolefig-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/rolefig-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: candidateToken\n  type: http\n  scheme: bearer\n  bearerFormat: jpme_<random-token>\n  description: Personal access token for the candidate's own account, issued and revoked on\n    the account page. Read-only or read and write; expires within one year. Never embed in browser\n    JavaScript.\n  sources:\n  - openapi/rolefig-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/rolefig-com/authentication/rolefig-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Job Board
- Hiring
- Pay Transparency
- Salary Calculator
- API Integrations
---
