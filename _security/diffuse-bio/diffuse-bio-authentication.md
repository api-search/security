---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: diffuse-bio-workflow-api-openapi.yml
  format: yaml
  label: Diffuse Bio Workflow API
  slug: diffuse-bio-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffuse-bio/openapi/diffuse-bio-workflow-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Diffuse Bio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Diffuse Bio secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Diffuse Bio
provider_slug: diffuse-bio
scheme_count: 1
schemes:
- description: API key for authentication. Can also be provided as Bearer token in Authorization header.
  in: header
  name: ApiKeyAuth
  parameter: X-Api-Key
  sources:
  - openapi/diffuse-bio-openapi.yml
  type: apiKey
slug: diffuse-bio-authentication
source_filename: diffuse-bio-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: derived\nsource: openapi/diffuse-bio-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: API key for authentication. Can also be provided as Bearer token in Authorization\n    header.\n  sources:\n  - openapi/diffuse-bio-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/diffuse-bio/authentication/diffuse-bio-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Biotechnology
- Protein Design
- Artificial Intelligence
- Drug Discovery
- Machine Learning
---
