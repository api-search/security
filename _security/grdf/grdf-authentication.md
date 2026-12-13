---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: grdf-catalog-api-openapi.yml
  format: yaml
  label: GRDF Catalog API
  slug: grdf-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-catalog-api-openapi.yml
- filename: grdf-dataset-api-openapi.yml
  format: yaml
  label: GRDF Dataset API
  slug: grdf-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-dataset-api-openapi.yml
- filename: grdf-donn-es-contractuelles-api-openapi.yml
  format: yaml
  label: GRDF Données contractuelles API
  slug: grdf-donn-es-contractuelles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-donn-es-contractuelles-api-openapi.yml
- filename: grdf-donn-es-d-injection-api-openapi.yml
  format: yaml
  label: GRDF Données d'injection API
  slug: grdf-donn-es-d-injection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-donn-es-d-injection-api-openapi.yml
- filename: grdf-donn-es-de-consommation-api-openapi.yml
  format: yaml
  label: GRDF Données de consommation API
  slug: grdf-donn-es-de-consommation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-donn-es-de-consommation-api-openapi.yml
- filename: grdf-donn-es-techniques-api-openapi.yml
  format: yaml
  label: GRDF Données techniques API
  slug: grdf-donn-es-techniques-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-donn-es-techniques-api-openapi.yml
- filename: grdf-droits-d-acc-s-api-openapi.yml
  format: yaml
  label: GRDF Droits d'accès API
  slug: grdf-droits-d-acc-s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-droits-d-acc-s-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: GRDF Authentication
name_suffix: Authentication
oauth_flows: []
overview: GRDF secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: GRDF
provider_slug: grdf
scheme_count: 2
schemes:
- description: API key to make authenticated requests.
  in: query
  name: apikey
  parameter: apikey
  sources:
  - openapi/grdf-opendata-explore-openapi.yml
  type: apiKey
- description: 'API GRDF ADICT: client_id and client_secret are issued once the contract is signed via the GRDF Espace Client and after the mandatory functional and technical workshop. The provider''s Postman collection also carries an authorization_code flow (customer consent journey, ''Parcours Client Connect'').'
  flows:
    clientCredentials:
      scopes:
        /adict/bas/v6: API GRDF ADICT sandbox (BAS)
        /adict/v2: API GRDF ADICT production
      tokenUrl: https://adict-connexion.grdf.fr/oauth2/aus5y2ta2uEHjCWIR417/v1/token
  name: adict-oauth2
  sources:
  - postman/grdf-adict-b2b-prod-v1.9.postman_collection.json
  - https://sites.grdf.fr/web/portail-api-grdf-adict/documentation-api-grdf-adict-production
  type: oauth2
slug: grdf-authentication
source_filename: grdf-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: searched\nsource: https://sites.grdf.fr/web/portail-api-grdf-adict/documentation-api-grdf-adict-production\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - query\nschemes:\n- name: apikey\n  type: apiKey\n  in: query\n  parameter: apikey\n  description: API key to make authenticated requests.\n  sources:\n  - openapi/grdf-opendata-explore-openapi.yml\n- name: adict-oauth2\n  type: oauth2\n  flows:\n    clientCredentials:\n      tokenUrl: https://adict-connexion.grdf.fr/oauth2/aus5y2ta2uEHjCWIR417/v1/token\n      scopes:\n        /adict/v2: API GRDF ADICT production\n        /adict/bas/v6: API GRDF ADICT sandbox (BAS)\n  description: 'API GRDF ADICT: client_id and client_secret are issued once the contract\n    is signed via the GRDF Espace Client and after the mandatory functional and technical\n    workshop. The provider''s Postman collection also carries an authorization_code\n    flow (customer consent journey, ''Parcours Client\
  \ Connect'').'\n  sources:\n  - postman/grdf-adict-b2b-prod-v1.9.postman_collection.json\n  - https://sites.grdf.fr/web/portail-api-grdf-adict/documentation-api-grdf-adict-production\ndocs: https://sites.grdf.fr/web/portail-api-grdf-adict/documentation-api-grdf-adict-production\n"
source_yaml_url: https://artifacts.apis.io/grdf/authentication/grdf-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- Energy
- Natural Gas
- Utilities
- Smart Metering
- Open Data
- Consumption Data
- France
---
