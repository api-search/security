---
anonymous_access: false
api_key_in: []
api_specs:
- filename: monarcha-country-border-api-openapi.yml
  format: yaml
  label: Monarcha Country Border API
  slug: monarcha-country-border-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-country-border-api-openapi.yml
- filename: monarcha-geocode-api-openapi.yml
  format: yaml
  label: Monarcha Geocode API
  slug: monarcha-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-geocode-api-openapi.yml
- filename: monarcha-health-api-openapi.yml
  format: yaml
  label: Monarcha Health API
  slug: monarcha-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-health-api-openapi.yml
- filename: monarcha-monarcha-gis-api-api-openapi.yml
  format: yaml
  label: Monarcha Monarcha GIS API
  slug: monarcha-monarcha-gis-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-monarcha-gis-api-api-openapi.yml
- filename: monarcha-nl-geocode-advanced-api-openapi.yml
  format: yaml
  label: Monarcha Nl Geocode Advanced API
  slug: monarcha-nl-geocode-advanced-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-nl-geocode-advanced-api-openapi.yml
- filename: monarcha-ocean-border-api-openapi.yml
  format: yaml
  label: Monarcha Ocean Border API
  slug: monarcha-ocean-border-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-ocean-border-api-openapi.yml
- filename: monarcha-osm-api-openapi.yml
  format: yaml
  label: Monarcha Osm API
  slug: monarcha-osm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-osm-api-openapi.yml
- filename: monarcha-water-feature-api-openapi.yml
  format: yaml
  label: Monarcha Water Feature API
  slug: monarcha-water-feature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-water-feature-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Monarcha Authentication
name_suffix: Authentication
oauth_flows: []
overview: Monarcha secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Monarcha
provider_slug: monarcha
scheme_count: 1
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/monarcha-openapi.json
  type: http
slug: monarcha-authentication
source_filename: monarcha-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: derived\nsource: openapi/monarcha-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/monarcha-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/monarcha/authentication/monarcha-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Predictive Analytics
- Enterprise Data
- Machine Learning
---
