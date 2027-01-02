---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: summize7b27-audit-events-api-openapi.yml
  format: yaml
  label: Summize Audit Events API
  slug: summize7b27-audit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/summize7b27/openapi/summize7b27-audit-events-api-openapi.yml
- filename: summize7b27-clause-manager-api-openapi.yml
  format: yaml
  label: Summize Clause Manager API
  slug: summize7b27-clause-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/summize7b27/openapi/summize7b27-clause-manager-api-openapi.yml
- filename: summize7b27-documents-api-openapi.yml
  format: yaml
  label: Summize Documents API
  slug: summize7b27-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/summize7b27/openapi/summize7b27-documents-api-openapi.yml
- filename: summize7b27-repository-api-openapi.yml
  format: yaml
  label: Summize Repository API
  slug: summize7b27-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/summize7b27/openapi/summize7b27-repository-api-openapi.yml
- filename: summize7b27-requests-api-openapi.yml
  format: yaml
  label: Summize Requests API
  slug: summize7b27-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/summize7b27/openapi/summize7b27-requests-api-openapi.yml
- filename: summize7b27-users-api-openapi.yml
  format: yaml
  label: Summize Users API
  slug: summize7b27-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/summize7b27/openapi/summize7b27-users-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Summize Authentication
name_suffix: Authentication
oauth_flows: []
overview: Summize secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Summize
provider_slug: summize7b27
scheme_count: 1
schemes:
- description: Your subscription key. Obtain one in the settings area of your Summize app.
  in: header
  name: subscriptionKey
  parameter: Ocp-Apim-Subscription-Key
  sources:
  - openapi/summize7b27-openapi.yml
  type: apiKey
slug: summize7b27-authentication
source_filename: summize7b27-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/summize7b27-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: subscriptionKey\n  type: apiKey\n  in: header\n  parameter: Ocp-Apim-Subscription-Key\n  description: Your subscription key. Obtain one in the settings area of your Summize app.\n  sources:\n  - openapi/summize7b27-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/summize7b27/authentication/summize7b27-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Contract Lifecycle Management
- Legal Tech
- Contract Management
- Artificial Intelligence
- Software-as-a-Service
---
