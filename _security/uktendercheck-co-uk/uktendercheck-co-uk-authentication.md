---
anonymous_access: false
api_key_in: []
api_specs:
- filename: uktendercheck-co-uk-bearer-api-api-openapi.yml
  format: yaml
  label: UK Tender Check Bearer API
  slug: uktendercheck-co-uk-bearer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uktendercheck-co-uk/openapi/uktendercheck-co-uk-bearer-api-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: UK Tender Check Authentication
name_suffix: Authentication
oauth_flows: []
overview: UK Tender Check secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: UK Tender Check
provider_slug: uktendercheck-co-uk
scheme_count: 1
schemes:
- bearerFormat: UK Tender Check API key
  description: Workspace key beginning tf_live_. Send it only in the Authorization header. Keys carry explicit tenders:read, fit:write and/or intelligence:read scopes.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/uktendercheck-co-uk-openapi.json
  type: http
slug: uktendercheck-co-uk-authentication
source_filename: uktendercheck-co-uk-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/uktendercheck-co-uk-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: UK Tender Check API key\n  description: Workspace key beginning tf_live_. Send it only in the Authorization header. Keys\n    carry explicit tenders:read, fit:write and/or intelligence:read scopes.\n  sources:\n  - openapi/uktendercheck-co-uk-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/uktendercheck-co-uk/authentication/uktendercheck-co-uk-authentication.yml
summary_line: http · 1 scheme
tags:
- Tender
- Procurement
- United Kingdom
- Software-as-a-Service
- Marketplace
---
