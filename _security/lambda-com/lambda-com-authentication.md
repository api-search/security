---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lambda-com-account-api-openapi.yml
  format: yaml
  label: Lambda Com Account API
  slug: lambda-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-com/openapi/lambda-com-account-api-openapi.yml
- filename: lambda-com-api-keys-api-openapi.yml
  format: yaml
  label: Lambda Com API keys API
  slug: lambda-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-com/openapi/lambda-com-api-keys-api-openapi.yml
- filename: lambda-com-audit-events-api-openapi.yml
  format: yaml
  label: Lambda Com Audit Events API
  slug: lambda-com-audit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-com/openapi/lambda-com-audit-events-api-openapi.yml
- filename: lambda-com-filesystems-api-openapi.yml
  format: yaml
  label: Lambda Com Filesystems API
  slug: lambda-com-filesystems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-com/openapi/lambda-com-filesystems-api-openapi.yml
- filename: lambda-com-firewalls-api-openapi.yml
  format: yaml
  label: Lambda Com Firewalls API
  slug: lambda-com-firewalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-com/openapi/lambda-com-firewalls-api-openapi.yml
- filename: lambda-com-groups-api-openapi.yml
  format: yaml
  label: Lambda Com Groups API
  slug: lambda-com-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-com/openapi/lambda-com-groups-api-openapi.yml
- filename: lambda-com-identities-api-openapi.yml
  format: yaml
  label: Lambda Com Identities API
  slug: lambda-com-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-com/openapi/lambda-com-identities-api-openapi.yml
- filename: lambda-com-images-api-openapi.yml
  format: yaml
  label: Lambda Com Images API
  slug: lambda-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-com/openapi/lambda-com-images-api-openapi.yml
- filename: lambda-com-instances-api-openapi.yml
  format: yaml
  label: Lambda Com Instances API
  slug: lambda-com-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-com/openapi/lambda-com-instances-api-openapi.yml
- filename: lambda-com-regions-api-openapi.yml
  format: yaml
  label: Lambda Com Regions API
  slug: lambda-com-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-com/openapi/lambda-com-regions-api-openapi.yml
- filename: lambda-com-roles-api-openapi.yml
  format: yaml
  label: Lambda Com Roles API
  slug: lambda-com-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-com/openapi/lambda-com-roles-api-openapi.yml
- filename: lambda-com-ssh-keys-api-openapi.yml
  format: yaml
  label: Lambda Com SSH keys API
  slug: lambda-com-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-com/openapi/lambda-com-ssh-keys-api-openapi.yml
- filename: lambda-com-support-tickets-api-openapi.yml
  format: yaml
  label: Lambda Com Support Tickets API
  slug: lambda-com-support-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-com/openapi/lambda-com-support-tickets-api-openapi.yml
- filename: lambda-com-workspaces-api-openapi.yml
  format: yaml
  label: Lambda Com Workspaces API
  slug: lambda-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-com/openapi/lambda-com-workspaces-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Lambda Com Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lambda Com secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Lambda Com
provider_slug: lambda-com
scheme_count: 2
schemes:
- description: 'Basic HTTP authentication. Allowed headers:

    * `Authorization: Basic <base64 encoding of api_key>:`

    * `Authorization: Basic <api_key>`'
  name: basicAuth
  scheme: basic
  sources:
  - openapi/lambda-com-openapi.json
  type: http
- description: 'Bearer HTTP authentication. Allowed headers:

    * `Authorization: Bearer <api_key>`'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/lambda-com-openapi.json
  type: http
slug: lambda-com-authentication
source_filename: lambda-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: derived\nsource: openapi/lambda-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  description: |-\n    Basic HTTP authentication. Allowed headers:\n    * `Authorization: Basic <base64 encoding of api_key>:`\n    * `Authorization: Basic <api_key>`\n  sources:\n  - openapi/lambda-com-openapi.json\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: |-\n    Bearer HTTP authentication. Allowed headers:\n    * `Authorization: Bearer <api_key>`\n  sources:\n  - openapi/lambda-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/lambda-com/authentication/lambda-com-authentication.yml
summary_line: http · 2 schemes
tags:
- AI Compute
- Cloud Infrastructure
- Supercomputers
- GPU Instances
- Enterprise AI
---
