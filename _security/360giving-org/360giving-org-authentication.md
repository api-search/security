---
anonymous_access: true
api_key_in:
- cookie
api_specs:
- filename: 360giving-org-grants-made-api-openapi.yml
  format: yaml
  label: 360Giving Grants Made API
  slug: 360giving-org-grants-made-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/360giving-org/openapi/360giving-org-grants-made-api-openapi.yml
- filename: 360giving-org-grants-received-api-openapi.yml
  format: yaml
  label: 360Giving Grants Received API
  slug: 360giving-org-grants-received-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/360giving-org/openapi/360giving-org-grants-received-api-openapi.yml
- filename: 360giving-org-org-api-openapi.yml
  format: yaml
  label: 360Giving Org API
  slug: 360giving-org-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/360giving-org/openapi/360giving-org-org-api-openapi.yml
auth_types:
- none
- http
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: 360Giving Authentication
name_suffix: Authentication
oauth_flows: []
overview: 360Giving secures its APIs with none, http, and apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: 360Giving
provider_slug: 360giving-org
scheme_count: 3
schemes:
- description: No authentication required for any endpoint (documented).
  name: anonymous
  sources:
  - https://www.360giving.org/api-docs/use/
  type: none
- documented: false
  name: basicAuth
  scheme: basic
  sources:
  - openapi/360giving-org-grants-api-openapi.yml
  type: http
- documented: false
  in: cookie
  name: cookieAuth
  parameter: sessionid
  sources:
  - openapi/360giving-org-grants-api-openapi.yml
  type: apiKey
slug: 360giving-org-authentication
source_filename: 360giving-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource:\n- https://www.360giving.org/api-docs/use/\n- openapi/360giving-org-grants-api-openapi.yml\ndocs: https://www.360giving.org/api-docs/use/\nsummary:\n  anonymous_access: true\n  note: \"The docs state: 'The 360Giving API provides read-only access to open datasets, and no authorisation is required to use it. All endpoints can be used without providing an authentication token.' Every operation in the served spec lists an empty security requirement ({}) as an alternative, so anonymous calls are valid. The basicAuth and cookieAuth schemes are framework defaults declared in the served spec and are not documented as a way to access the API.\"\n  types:\n  - none\n  - http\n  - apiKey\n  api_key_in:\n  - cookie\nschemes:\n- name: anonymous\n  type: none\n  description: No authentication required for any endpoint (documented).\n  sources:\n  - https://www.360giving.org/api-docs/use/\n- name: basicAuth\n  type: http\n  scheme: basic\n\
  \  documented: false\n  sources:\n  - openapi/360giving-org-grants-api-openapi.yml\n- name: cookieAuth\n  type: apiKey\n  in: cookie\n  parameter: sessionid\n  documented: false\n  sources:\n  - openapi/360giving-org-grants-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/360giving-org/authentication/360giving-org-authentication.yml
summary_line: none/http/apiKey · 3 schemes
tags:
- Company
- Philanthropy
- Grants
- Open Data
- Charity
- Nonprofit
- Data Standards
- United Kingdom
---
