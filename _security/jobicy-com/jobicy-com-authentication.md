---
anonymous_access: false
api_key_in: []
api_specs:
- filename: jobicy-com-remote-jobs-api-openapi.yml
  format: yaml
  label: Jobicy Remote Jobs API
  slug: jobicy-com-remote-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobicy-com/openapi/jobicy-com-remote-jobs-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Jobicy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Jobicy secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Jobicy
provider_slug: jobicy-com
scheme_count: 1
schemes:
- description: 'Optional Commercial Jobs API key issued by the Jobicy API Dashboard. Send Authorization: Bearer API_KEY on every page. Public requests require no authorization. This is an opaque API key, not a JWT. Supplying a key can debit the API wallet for new direct-link jobs.'
  name: CommercialApiKey
  scheme: bearer
  sources:
  - openapi/jobicy-com-openapi.json
  type: http
slug: jobicy-com-authentication
source_filename: jobicy-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: derived\nsource: openapi/jobicy-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: CommercialApiKey\n  type: http\n  scheme: bearer\n  description: 'Optional Commercial Jobs API key issued by the Jobicy API Dashboard. Send Authorization:\n    Bearer API_KEY on every page. Public requests require no authorization. This is an opaque\n    API key, not a JWT. Supplying a key can debit the API wallet for new direct-link jobs.'\n  sources:\n  - openapi/jobicy-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/jobicy-com/authentication/jobicy-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
---
