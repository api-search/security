---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: lagrandecarte-fr-adresses-api-openapi.yml
  format: yaml
  label: La Grande Carte Adresses API
  slug: lagrandecarte-fr-adresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lagrandecarte-fr/openapi/lagrandecarte-fr-adresses-api-openapi.yml
- filename: lagrandecarte-fr-communes-api-openapi.yml
  format: yaml
  label: La Grande Carte Communes API
  slug: lagrandecarte-fr-communes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lagrandecarte-fr/openapi/lagrandecarte-fr-communes-api-openapi.yml
- filename: lagrandecarte-fr-departements-api-openapi.yml
  format: yaml
  label: La Grande Carte Départements API
  slug: lagrandecarte-fr-departements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lagrandecarte-fr/openapi/lagrandecarte-fr-departements-api-openapi.yml
- filename: lagrandecarte-fr-parcelles-api-openapi.yml
  format: yaml
  label: La Grande Carte Parcelles API
  slug: lagrandecarte-fr-parcelles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lagrandecarte-fr/openapi/lagrandecarte-fr-parcelles-api-openapi.yml
- filename: lagrandecarte-fr-regions-api-openapi.yml
  format: yaml
  label: La Grande Carte Régions API
  slug: lagrandecarte-fr-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lagrandecarte-fr/openapi/lagrandecarte-fr-regions-api-openapi.yml
- filename: lagrandecarte-fr-service-api-openapi.yml
  format: yaml
  label: La Grande Carte Service API
  slug: lagrandecarte-fr-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lagrandecarte-fr/openapi/lagrandecarte-fr-service-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: La Grande Carte Authentication
name_suffix: Authentication
oauth_flows: []
overview: La Grande Carte secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: La Grande Carte
provider_slug: lagrandecarte-fr
scheme_count: 1
schemes:
- description: Minted from your account at https://lagrandecarte.fr/compte.
  in: header
  name: ApiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/openapi.json
  type: apiKey
slug: lagrandecarte-fr-authentication
source_filename: lagrandecarte-fr-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Minted from your account at https://lagrandecarte.fr/compte.\n  sources:\n  - openapi/openapi.json\n"
source_yaml_url: https://artifacts.apis.io/lagrandecarte-fr/authentication/lagrandecarte-fr-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Open Data
- France
- Geospatial
- Real Estate
- Environment
---
