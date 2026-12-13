---
anonymous_access: false
api_key_in: []
api_specs:
- filename: safegrd-dev-certificates-api-openapi.yml
  format: yaml
  label: SafeGrd Certificates API
  slug: safegrd-dev-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-certificates-api-openapi.yml
- filename: safegrd-dev-nodes-api-openapi.yml
  format: yaml
  label: SafeGrd Nodes API
  slug: safegrd-dev-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-nodes-api-openapi.yml
- filename: safegrd-dev-orgs-api-openapi.yml
  format: yaml
  label: SafeGrd Orgs API
  slug: safegrd-dev-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-orgs-api-openapi.yml
- filename: safegrd-dev-plans-api-openapi.yml
  format: yaml
  label: SafeGrd Plans API
  slug: safegrd-dev-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-plans-api-openapi.yml
- filename: safegrd-dev-projects-api-openapi.yml
  format: yaml
  label: SafeGrd Projects API
  slug: safegrd-dev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-projects-api-openapi.yml
- filename: safegrd-dev-restores-api-openapi.yml
  format: yaml
  label: SafeGrd Restores API
  slug: safegrd-dev-restores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-restores-api-openapi.yml
- filename: safegrd-dev-snapshots-api-openapi.yml
  format: yaml
  label: SafeGrd Snapshots API
  slug: safegrd-dev-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-snapshots-api-openapi.yml
- filename: safegrd-dev-storage-api-openapi.yml
  format: yaml
  label: SafeGrd Storage API
  slug: safegrd-dev-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-storage-api-openapi.yml
- filename: safegrd-dev-summary-api-openapi.yml
  format: yaml
  label: SafeGrd Summary API
  slug: safegrd-dev-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-summary-api-openapi.yml
- filename: safegrd-dev-verifications-api-openapi.yml
  format: yaml
  label: SafeGrd Verifications API
  slug: safegrd-dev-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-verifications-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SafeGrd Authentication
name_suffix: Authentication
oauth_flows: []
overview: SafeGrd secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SafeGrd
provider_slug: safegrd-dev
scheme_count: 1
schemes:
- description: A personal access token (sg_pat_...)
  name: bearer
  scheme: bearer
  sources:
  - openapi/safegrd-dev-openapi.json
  type: http
slug: safegrd-dev-authentication
source_filename: safegrd-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/safegrd-dev-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A personal access token (sg_pat_...)\n  sources:\n  - openapi/safegrd-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/safegrd-dev/authentication/safegrd-dev-authentication.yml
summary_line: http · 1 scheme
tags:
- Backup
- Database
- Cloud
- Security
- Automation
---
