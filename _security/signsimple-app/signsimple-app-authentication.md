---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: signsimple-app-agentdocuments-api-openapi.yml
  format: yaml
  label: Sign Simple Agent Documents API
  slug: signsimple-app-agentdocuments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signsimple-app/openapi/signsimple-app-agentdocuments-api-openapi.yml
- filename: signsimple-app-agentsend-api-openapi.yml
  format: yaml
  label: Sign Simple Agent Send API
  slug: signsimple-app-agentsend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signsimple-app/openapi/signsimple-app-agentsend-api-openapi.yml
- filename: signsimple-app-agentstatus-api-openapi.yml
  format: yaml
  label: Sign Simple Agent Status API
  slug: signsimple-app-agentstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signsimple-app/openapi/signsimple-app-agentstatus-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Sign Simple Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sign Simple secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Sign Simple
provider_slug: signsimple-app
scheme_count: 2
schemes:
- in: header
  name: ApiKeyHeader
  parameter: X-Api-Key
  sources:
  - openapi/signsimple-app-openapi.yml
  type: apiKey
- description: The ss_live_... API key as a bearer token
  name: BearerKey
  scheme: bearer
  sources:
  - openapi/signsimple-app-openapi.yml
  type: http
slug: signsimple-app-authentication
source_filename: signsimple-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/signsimple-app-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  sources:\n  - openapi/signsimple-app-openapi.yml\n- name: BearerKey\n  type: http\n  scheme: bearer\n  description: The ss_live_... API key as a bearer token\n  sources:\n  - openapi/signsimple-app-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/signsimple-app/authentication/signsimple-app-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- E-Signature
- Free
- Software-as-a-Service
- Document Management
---
