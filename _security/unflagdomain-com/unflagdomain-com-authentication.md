---
anonymous_access: false
api_key_in: []
api_specs:
- filename: unflagdomain-com-scan-api-openapi.yml
  format: yaml
  label: unflagdomain Scan API
  slug: unflagdomain-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unflagdomain-com/openapi/unflagdomain-com-scan-api-openapi.yml
- filename: unflagdomain-com-service-api-openapi.yml
  format: yaml
  label: unflagdomain Service API
  slug: unflagdomain-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unflagdomain-com/openapi/unflagdomain-com-service-api-openapi.yml
- filename: unflagdomain-com-stats-api-openapi.yml
  format: yaml
  label: unflagdomain Stats API
  slug: unflagdomain-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unflagdomain-com/openapi/unflagdomain-com-stats-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: unflagdomain Authentication
name_suffix: Authentication
oauth_flows: []
overview: unflagdomain secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: unflagdomain
provider_slug: unflagdomain-com
scheme_count: 1
schemes:
- description: Optional personal API token (ufd_…) from /dashboard/api-tokens. With it, the hourly fresh-scan budget is counted per token instead of per IP address.
  name: apiToken
  scheme: bearer
  sources:
  - openapi/unflagdomain-com-openapi.json
  type: http
slug: unflagdomain-com-authentication
source_filename: unflagdomain-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/unflagdomain-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiToken\n  type: http\n  scheme: bearer\n  description: Optional personal API token (ufd_…) from /dashboard/api-tokens. With it, the\n    hourly fresh-scan budget is counted per token instead of per IP address.\n  sources:\n  - openapi/unflagdomain-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/unflagdomain-com/authentication/unflagdomain-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Blacklist
- Domain
- Security
- delisting
- Removal
---
