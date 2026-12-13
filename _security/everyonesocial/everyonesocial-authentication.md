---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: everyonesocial-endpoints-content-api-openapi.yml
  format: yaml
  label: EveryoneSocial Endpoints - Content API
  slug: everyonesocial-endpoints-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-endpoints-content-api-openapi.yml
- filename: everyonesocial-endpoints-disclosure-api-openapi.yml
  format: yaml
  label: EveryoneSocial Endpoints - Disclosure API
  slug: everyonesocial-endpoints-disclosure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-endpoints-disclosure-api-openapi.yml
- filename: everyonesocial-endpoints-group-api-openapi.yml
  format: yaml
  label: EveryoneSocial Endpoints - Group API
  slug: everyonesocial-endpoints-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-endpoints-group-api-openapi.yml
- filename: everyonesocial-endpoints-sharestat-api-openapi.yml
  format: yaml
  label: EveryoneSocial Endpoints - ShareStat API
  slug: everyonesocial-endpoints-sharestat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-endpoints-sharestat-api-openapi.yml
- filename: everyonesocial-publish-content-process-api-openapi.yml
  format: yaml
  label: EveryoneSocial Publish Content Process API
  slug: everyonesocial-publish-content-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-publish-content-process-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: EveryoneSocial Authentication
name_suffix: Authentication
oauth_flows: []
overview: EveryoneSocial secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: EveryoneSocial
provider_slug: everyonesocial
scheme_count: 1
schemes:
- in: header
  name: everyonesocial_pool
  parameter: Authorization
  sources:
  - openapi/everyonesocial-openapi.yml
  type: apiKey
slug: everyonesocial-authentication
source_filename: everyonesocial-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: derived\nsource: openapi/everyonesocial-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: everyonesocial_pool\n  type: apiKey\n  in: header\n  parameter: Authorization\n  sources:\n  - openapi/everyonesocial-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/everyonesocial/authentication/everyonesocial-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Employee Advocacy
- Marketing
- Software-as-a-Service
- Enterprise
---
