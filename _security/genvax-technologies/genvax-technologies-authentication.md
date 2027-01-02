---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: genvax-technologies-secure-api-openapi.yml
  format: yaml
  label: Genvax Technologies Secure API
  slug: genvax-technologies-secure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genvax-technologies/openapi/genvax-technologies-secure-api-openapi.yml
- filename: genvax-technologies-sequences-api-openapi.yml
  format: yaml
  label: Genvax Technologies Sequences API
  slug: genvax-technologies-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genvax-technologies/openapi/genvax-technologies-sequences-api-openapi.yml
- filename: genvax-technologies-status-api-openapi.yml
  format: yaml
  label: Genvax Technologies Status API
  slug: genvax-technologies-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genvax-technologies/openapi/genvax-technologies-status-api-openapi.yml
- filename: genvax-technologies-unsecure-api-openapi.yml
  format: yaml
  label: Genvax Technologies Unsecure API
  slug: genvax-technologies-unsecure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genvax-technologies/openapi/genvax-technologies-unsecure-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Genvax Technologies Authentication
name_suffix: Authentication
oauth_flows: []
overview: Genvax Technologies secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Genvax Technologies
provider_slug: genvax-technologies
scheme_count: 2
schemes:
- in: header
  name: api_key
  parameter: Api-Key
  sources:
  - openapi/genvax-technologies-openapi.yml
  type: apiKey
- in: header
  name: email
  parameter: email
  sources:
  - openapi/genvax-technologies-openapi.yml
  type: apiKey
slug: genvax-technologies-authentication
source_filename: genvax-technologies-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: derived\nsource: openapi/genvax-technologies-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: api_key\n  type: apiKey\n  in: header\n  parameter: Api-Key\n  sources:\n  - openapi/genvax-technologies-openapi.yml\n- name: email\n  type: apiKey\n  in: header\n  parameter: email\n  sources:\n  - openapi/genvax-technologies-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/genvax-technologies/authentication/genvax-technologies-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- mRNA Vaccines
- Animal Health
- Livestock
- Biotechnology
---
