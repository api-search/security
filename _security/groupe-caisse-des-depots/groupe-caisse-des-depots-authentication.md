---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: groupe-caisse-des-depots-catalog-api-openapi.yml
  format: yaml
  label: Groupe Caisse des Dépôts Catalog API
  slug: groupe-caisse-des-depots-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groupe-caisse-des-depots/openapi/groupe-caisse-des-depots-catalog-api-openapi.yml
- filename: groupe-caisse-des-depots-dataset-api-openapi.yml
  format: yaml
  label: Groupe Caisse des Dépôts Dataset API
  slug: groupe-caisse-des-depots-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groupe-caisse-des-depots/openapi/groupe-caisse-des-depots-dataset-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Groupe Caisse des Dépôts Authentication
name_suffix: Authentication
oauth_flows: []
overview: Groupe Caisse des Dépôts secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Groupe Caisse des Dépôts
provider_slug: groupe-caisse-des-depots
scheme_count: 1
schemes:
- description: API key to make authenticated requests.
  in: query
  name: apikey
  parameter: apikey
  sources:
  - openapi/groupe-caisse-des-depots-opendata-explore-api-openapi.yml
  type: apiKey
slug: groupe-caisse-des-depots-authentication
source_filename: groupe-caisse-des-depots-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/groupe-caisse-des-depots-opendata-explore-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - query\nschemes:\n- name: apikey\n  type: apiKey\n  in: query\n  parameter: apikey\n  description: API key to make authenticated requests.\n  sources:\n  - openapi/groupe-caisse-des-depots-opendata-explore-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/groupe-caisse-des-depots/authentication/groupe-caisse-des-depots-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Public Sector
- Financial Services
- Open Data
- France
- Government
---
