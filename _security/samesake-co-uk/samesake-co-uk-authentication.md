---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: samesake-co-uk-openapi.yml
  format: yaml
  label: Samesake API
  slug: samesake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samesake-co-uk/openapi/samesake-co-uk-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Samesake Authentication
name_suffix: Authentication
oauth_flows: []
overview: Samesake secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Samesake
provider_slug: samesake-co-uk
scheme_count: 1
schemes:
- description: 'The source''s API key. An admin issues it in Samesake (app.samesake.co.uk), under Admin, then Sources. Keep it secret: anyone who has it can change the source''s records.'
  in: header
  name: ApiKey
  parameter: X-Api-Key
  sources:
  - openapi/samesake-co-uk-openapi.yml
  type: apiKey
slug: samesake-co-uk-authentication
source_filename: samesake-co-uk-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/samesake-co-uk-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: 'The source''s API key. An admin issues it in Samesake (app.samesake.co.uk),\n    under Admin, then Sources. Keep it secret: anyone who has it can change the source''s records.'\n  sources:\n  - openapi/samesake-co-uk-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/samesake-co-uk/authentication/samesake-co-uk-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Identity Resolution
- Customer Data
- Record Matching
- Master Data Management
- Data Quality
- OData
- United Kingdom
---
