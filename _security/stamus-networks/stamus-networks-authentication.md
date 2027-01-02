---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stamus-networks-compose-api-openapi.yml
  format: yaml
  label: Stamus Networks Compose API
  slug: stamus-networks-compose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamus-networks/openapi/stamus-networks-compose-api-openapi.yml
- filename: stamus-networks-config-api-openapi.yml
  format: yaml
  label: Stamus Networks Config API
  slug: stamus-networks-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamus-networks/openapi/stamus-networks-config-api-openapi.yml
- filename: stamus-networks-example-api-openapi.yml
  format: yaml
  label: Stamus Networks Example API
  slug: stamus-networks-example-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamus-networks/openapi/stamus-networks-example-api-openapi.yml
- filename: stamus-networks-logs-api-openapi.yml
  format: yaml
  label: Stamus Networks Logs API
  slug: stamus-networks-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamus-networks/openapi/stamus-networks-logs-api-openapi.yml
- filename: stamus-networks-reboot-api-openapi.yml
  format: yaml
  label: Stamus Networks Reboot API
  slug: stamus-networks-reboot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamus-networks/openapi/stamus-networks-reboot-api-openapi.yml
- filename: stamus-networks-upload-api-openapi.yml
  format: yaml
  label: Stamus Networks Upload API
  slug: stamus-networks-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamus-networks/openapi/stamus-networks-upload-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Stamus Networks Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stamus Networks secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Stamus Networks
provider_slug: stamus-networks
scheme_count: 1
schemes:
- name: BasicAuth
  scheme: basic
  sources:
  - openapi/stamus-networks-stamusd-openapi.yml
  type: http
slug: stamus-networks-authentication
source_filename: stamus-networks-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/stamus-networks-stamusd-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BasicAuth\n  type: http\n  scheme: basic\n  sources:\n  - openapi/stamus-networks-stamusd-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/stamus-networks/authentication/stamus-networks-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Cybersecurity
- Network Detection and Response
- Threat Detection
- Suricata
- Network Security
---
