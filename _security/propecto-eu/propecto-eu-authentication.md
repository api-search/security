---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: propecto-eu-aides-api-openapi.yml
  format: yaml
  label: Propecto Aides API
  slug: propecto-eu-aides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-aides-api-openapi.yml
- filename: propecto-eu-documents-api-openapi.yml
  format: yaml
  label: Propecto Documents API
  slug: propecto-eu-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-documents-api-openapi.yml
- filename: propecto-eu-march-s-publics-api-openapi.yml
  format: yaml
  label: Propecto Marchés publics API
  slug: propecto-eu-march-s-publics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-march-s-publics-api-openapi.yml
- filename: propecto-eu-marques-api-openapi.yml
  format: yaml
  label: Propecto Marques API
  slug: propecto-eu-marques-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-marques-api-openapi.yml
- filename: propecto-eu-service-api-openapi.yml
  format: yaml
  label: Propecto Service API
  slug: propecto-eu-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-service-api-openapi.yml
- filename: propecto-eu-soci-t-s-api-openapi.yml
  format: yaml
  label: Propecto Sociétés API
  slug: propecto-eu-soci-t-s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-soci-t-s-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Propecto Authentication
name_suffix: Authentication
oauth_flows: []
overview: Propecto secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Propecto
provider_slug: propecto-eu
scheme_count: 2
schemes:
- description: Clé d'API Propecto (préfixe ppo_).
  in: header
  name: cleApi
  parameter: x-api-cle
  sources:
  - openapi/prospecto-eu-openapi.json
  type: apiKey
- description: 'La même clé, en Authorization: Bearer.'
  name: bearer
  scheme: bearer
  sources:
  - openapi/prospecto-eu-openapi.json
  type: http
slug: propecto-eu-authentication
source_filename: propecto-eu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/prospecto-eu-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: cleApi\n  type: apiKey\n  in: header\n  parameter: x-api-cle\n  description: Clé d'API Propecto (préfixe ppo_).\n  sources:\n  - openapi/prospecto-eu-openapi.json\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'La même clé, en Authorization: Bearer.'\n  sources:\n  - openapi/prospecto-eu-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/propecto-eu/authentication/propecto-eu-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Business Intelligence
- Directory
- Market Data
- French
- B2B
---
