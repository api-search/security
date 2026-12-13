---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ncku-activities-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Activities API
  slug: ncku-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-activities-api-openapi.yml
- filename: ncku-client-prefixes-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Client Prefixes API
  slug: ncku-client-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-client-prefixes-api-openapi.yml
- filename: ncku-clients-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Clients API
  slug: ncku-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-clients-api-openapi.yml
- filename: ncku-credentials-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Credentials API
  slug: ncku-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-credentials-api-openapi.yml
- filename: ncku-doi-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Doi API
  slug: ncku-doi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-doi-api-openapi.yml
- filename: ncku-dois-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Dois API
  slug: ncku-dois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-dois-api-openapi.yml
- filename: ncku-events-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Events API
  slug: ncku-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-events-api-openapi.yml
- filename: ncku-heartbeat-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Heartbeat API
  slug: ncku-heartbeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-heartbeat-api-openapi.yml
- filename: ncku-media-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Media API
  slug: ncku-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-media-api-openapi.yml
- filename: ncku-metadata-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Metadata API
  slug: ncku-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-metadata-api-openapi.yml
- filename: ncku-prefixes-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Prefixes API
  slug: ncku-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-prefixes-api-openapi.yml
- filename: ncku-provider-prefixes-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Provider Prefixes API
  slug: ncku-provider-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-provider-prefixes-api-openapi.yml
- filename: ncku-providers-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Providers API
  slug: ncku-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-providers-api-openapi.yml
- filename: ncku-reports-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Reports API
  slug: ncku-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-reports-api-openapi.yml
- filename: ncku-repositories-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Repositories API
  slug: ncku-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-repositories-api-openapi.yml
- filename: ncku-usage-tracker-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Usage Tracker API
  slug: ncku-usage-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-usage-tracker-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: National Cheng Kung University Authentication
name_suffix: Authentication
oauth_flows: []
overview: National Cheng Kung University secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: National Cheng Kung University
provider_slug: ncku
scheme_count: 2
schemes:
- name: sec0
  scheme: basic
  sources:
  - openapi/ncku-mds-api-openapi.yml
  - openapi/ncku-rest-api-openapi.yml
  type: http
- bearerFormat: JWT
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/ncku-rest-api-openapi.yml
  type: http
slug: ncku-authentication
source_filename: ncku-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/ncku-mds-api-openapi.yml, openapi/ncku-rest-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: sec0\n  type: http\n  scheme: basic\n  sources:\n  - openapi/ncku-mds-api-openapi.yml\n  - openapi/ncku-rest-api-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/ncku-rest-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/ncku/authentication/ncku-authentication.yml
summary_line: http · 2 schemes
tags:
- University
- Higher Education
- Education
- Taiwan
- Asia
- Public Research University
- Open Data
- CKAN
- Research Data
- Library
- Course Catalog
- Institutional Repository
---
