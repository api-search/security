---
anonymous_access: false
api_key_in: []
api_specs:
- filename: standards-new-documents-api-openapi.yml
  format: yaml
  label: Standards Documents API
  slug: standards-new-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standards-new/openapi/standards-new-documents-api-openapi.yml
- filename: standards-new-files-api-openapi.yml
  format: yaml
  label: Standards Files API
  slug: standards-new-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standards-new/openapi/standards-new-files-api-openapi.yml
- filename: standards-new-records-api-openapi.yml
  format: yaml
  label: Standards Records API
  slug: standards-new-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standards-new/openapi/standards-new-records-api-openapi.yml
- filename: standards-new-schema-api-openapi.yml
  format: yaml
  label: Standards Schema API
  slug: standards-new-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standards-new/openapi/standards-new-schema-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Standards Authentication
name_suffix: Authentication
oauth_flows: []
overview: Standards secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Standards
provider_slug: standards-new
scheme_count: 1
schemes:
- bearerFormat: JWT
  name: bearer
  scheme: bearer
  sources:
  - openapi/standards-new-openapi.json
  type: http
slug: standards-new-authentication
source_filename: standards-new-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/standards-new-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/standards-new-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/standards-new/authentication/standards-new-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Collaboration
- Workspace
- Financial Services
- Productivity
---
