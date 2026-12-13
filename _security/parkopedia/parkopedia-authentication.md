---
anonymous_access: false
api_key_in: []
api_specs:
- filename: parkopedia-health-api-openapi.yml
  format: yaml
  label: Parkopedia Health API
  slug: parkopedia-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkopedia/openapi/parkopedia-health-api-openapi.yml
- filename: parkopedia-ingestor-api-api-openapi.yml
  format: yaml
  label: Parkopedia Ingestor API
  slug: parkopedia-ingestor-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkopedia/openapi/parkopedia-ingestor-api-api-openapi.yml
- filename: parkopedia-photos-api-openapi.yml
  format: yaml
  label: Parkopedia Photos API
  slug: parkopedia-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkopedia/openapi/parkopedia-photos-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Parkopedia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Parkopedia secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Parkopedia
provider_slug: parkopedia
scheme_count: 1
schemes:
- name: HTTPBasic
  scheme: basic
  sources:
  - openapi/ppds-ingestor-dev.json
  - openapi/ppds-ingestor.json
  type: http
slug: parkopedia-authentication
source_filename: parkopedia-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/ppds-ingestor-dev.json, openapi/ppds-ingestor.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBasic\n  type: http\n  scheme: basic\n  sources:\n  - openapi/ppds-ingestor-dev.json\n  - openapi/ppds-ingestor.json\n"
source_yaml_url: https://artifacts.apis.io/parkopedia/authentication/parkopedia-authentication.yml
summary_line: http · 1 scheme
tags:
- Parking
- Connected Vehicles
- Mobility
- Mapping
- Location Data
---
