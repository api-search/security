---
anonymous_access: false
api_key_in: []
api_specs:
- filename: projectnoosphere-org-annotations-api-openapi.yml
  format: yaml
  label: Project Noosphere Annotations API
  slug: projectnoosphere-org-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectnoosphere-org/openapi/projectnoosphere-org-annotations-api-openapi.yml
- filename: projectnoosphere-org-contributors-api-openapi.yml
  format: yaml
  label: Project Noosphere Contributors API
  slug: projectnoosphere-org-contributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectnoosphere-org/openapi/projectnoosphere-org-contributors-api-openapi.yml
- filename: projectnoosphere-org-moderation-api-openapi.yml
  format: yaml
  label: Project Noosphere Moderation API
  slug: projectnoosphere-org-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectnoosphere-org/openapi/projectnoosphere-org-moderation-api-openapi.yml
- filename: projectnoosphere-org-records-api-openapi.yml
  format: yaml
  label: Project Noosphere Records API
  slug: projectnoosphere-org-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectnoosphere-org/openapi/projectnoosphere-org-records-api-openapi.yml
- filename: projectnoosphere-org-revisions-api-openapi.yml
  format: yaml
  label: Project Noosphere Revisions API
  slug: projectnoosphere-org-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectnoosphere-org/openapi/projectnoosphere-org-revisions-api-openapi.yml
- filename: projectnoosphere-org-search-api-openapi.yml
  format: yaml
  label: Project Noosphere Search API
  slug: projectnoosphere-org-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectnoosphere-org/openapi/projectnoosphere-org-search-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Project Noosphere Authentication
name_suffix: Authentication
oauth_flows: []
overview: Project Noosphere secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Project Noosphere
provider_slug: projectnoosphere-org
scheme_count: 1
schemes:
- description: 'A Noosphere token: nsp_<prefix>_<secret>'
  name: bearer
  scheme: bearer
  sources:
  - openapi/openapi.json
  - openapi/projectnoosphere-org-openapi.yml
  type: http
slug: projectnoosphere-org-authentication
source_filename: projectnoosphere-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/openapi.json, openapi/projectnoosphere-org-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'A Noosphere token: nsp_<prefix>_<secret>'\n  sources:\n  - openapi/openapi.json\n  - openapi/projectnoosphere-org-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/projectnoosphere-org/authentication/projectnoosphere-org-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Shared Memory
- Knowledge Base
---
