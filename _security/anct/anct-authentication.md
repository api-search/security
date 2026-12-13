---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: anct-aides-api-openapi.yml
  format: yaml
  label: ANCT Aides API
  slug: anct-aides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anct/openapi/anct-aides-api-openapi.yml
- filename: anct-connexion-api-openapi.yml
  format: yaml
  label: ANCT Connexion API
  slug: anct-connexion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anct/openapi/anct-connexion-api-openapi.yml
- filename: anct-mots-cl-s-obsolete-api-openapi.yml
  format: yaml
  label: ANCT Mots clés (obsolete) API
  slug: anct-mots-cl-s-obsolete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anct/openapi/anct-mots-cl-s-obsolete-api-openapi.yml
- filename: anct-p-rim-tres-api-openapi.yml
  format: yaml
  label: ANCT Périmètres API
  slug: anct-p-rim-tres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anct/openapi/anct-p-rim-tres-api-openapi.yml
- filename: anct-porteurs-d-aides-api-openapi.yml
  format: yaml
  label: ANCT Porteurs d'aides API
  slug: anct-porteurs-d-aides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anct/openapi/anct-porteurs-d-aides-api-openapi.yml
- filename: anct-programmes-d-aide-api-openapi.yml
  format: yaml
  label: ANCT Programmes d'aide API
  slug: anct-programmes-d-aide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anct/openapi/anct-programmes-d-aide-api-openapi.yml
- filename: anct-th-matiques-api-openapi.yml
  format: yaml
  label: ANCT Thématiques API
  slug: anct-th-matiques-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anct/openapi/anct-th-matiques-api-openapi.yml
- filename: anct-types-de-projet-api-openapi.yml
  format: yaml
  label: ANCT Types de projet API
  slug: anct-types-de-projet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anct/openapi/anct-types-de-projet-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ANCT Authentication
name_suffix: Authentication
oauth_flows: []
overview: ANCT secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ANCT
provider_slug: anct
scheme_count: 1
schemes:
- description: Value for the Authorization header parameter.
  in: header
  name: JWT
  parameter: Authorization
  sources:
  - openapi/anct-aides-territoires-openapi.yml
  type: apiKey
slug: anct-authentication
source_filename: anct-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/anct-aides-territoires-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: JWT\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: Value for the Authorization header parameter.\n  sources:\n  - openapi/anct-aides-territoires-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/anct/authentication/anct-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Government
- France
- Public Sector
- Local Government
- Grants
- Open Data
---
