---
anonymous_access: false
api_key_in: []
api_specs:
- filename: university-of-bern-activities-api-openapi.yml
  format: yaml
  label: University of Bern Activities API
  slug: university-of-bern-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-activities-api-openapi.yml
- filename: university-of-bern-client-prefixes-api-openapi.yml
  format: yaml
  label: University of Bern Client Prefixes API
  slug: university-of-bern-client-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-client-prefixes-api-openapi.yml
- filename: university-of-bern-clients-api-openapi.yml
  format: yaml
  label: University of Bern Clients API
  slug: university-of-bern-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-clients-api-openapi.yml
- filename: university-of-bern-credentials-api-openapi.yml
  format: yaml
  label: University of Bern Credentials API
  slug: university-of-bern-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-credentials-api-openapi.yml
- filename: university-of-bern-doi-api-openapi.yml
  format: yaml
  label: University of Bern Doi API
  slug: university-of-bern-doi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-doi-api-openapi.yml
- filename: university-of-bern-dois-api-openapi.yml
  format: yaml
  label: University of Bern Dois API
  slug: university-of-bern-dois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-dois-api-openapi.yml
- filename: university-of-bern-events-api-openapi.yml
  format: yaml
  label: University of Bern Events API
  slug: university-of-bern-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-events-api-openapi.yml
- filename: university-of-bern-heartbeat-api-openapi.yml
  format: yaml
  label: University of Bern Heartbeat API
  slug: university-of-bern-heartbeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-heartbeat-api-openapi.yml
- filename: university-of-bern-media-api-openapi.yml
  format: yaml
  label: University of Bern Media API
  slug: university-of-bern-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-media-api-openapi.yml
- filename: university-of-bern-metadata-api-openapi.yml
  format: yaml
  label: University of Bern Metadata API
  slug: university-of-bern-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-metadata-api-openapi.yml
- filename: university-of-bern-prefixes-api-openapi.yml
  format: yaml
  label: University of Bern Prefixes API
  slug: university-of-bern-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-prefixes-api-openapi.yml
- filename: university-of-bern-provider-prefixes-api-openapi.yml
  format: yaml
  label: University of Bern Provider Prefixes API
  slug: university-of-bern-provider-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-provider-prefixes-api-openapi.yml
- filename: university-of-bern-providers-api-openapi.yml
  format: yaml
  label: University of Bern Providers API
  slug: university-of-bern-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-providers-api-openapi.yml
- filename: university-of-bern-reports-api-openapi.yml
  format: yaml
  label: University of Bern Reports API
  slug: university-of-bern-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-reports-api-openapi.yml
- filename: university-of-bern-repositories-api-openapi.yml
  format: yaml
  label: University of Bern Repositories API
  slug: university-of-bern-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-repositories-api-openapi.yml
- filename: university-of-bern-usage-tracker-api-openapi.yml
  format: yaml
  label: University of Bern Usage Tracker API
  slug: university-of-bern-usage-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-usage-tracker-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: University of Bern Authentication
name_suffix: Authentication
oauth_flows: []
overview: University of Bern secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: University of Bern
provider_slug: university-of-bern
scheme_count: 2
schemes:
- name: sec0
  scheme: basic
  sources:
  - openapi/university-of-bern-mds-api-openapi.yml
  - openapi/university-of-bern-rest-api-openapi.yml
  type: http
- bearerFormat: JWT
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/university-of-bern-rest-api-openapi.yml
  type: http
slug: university-of-bern-authentication
source_filename: university-of-bern-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: derived\nsource: openapi/university-of-bern-mds-api-openapi.yml, openapi/university-of-bern-rest-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: sec0\n  type: http\n  scheme: basic\n  sources:\n  - openapi/university-of-bern-mds-api-openapi.yml\n  - openapi/university-of-bern-rest-api-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/university-of-bern-rest-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/university-of-bern/authentication/university-of-bern-authentication.yml
summary_line: http · 2 schemes
tags:
- University
- Higher Education
- Education
- Switzerland
- Public Research University
- Research
- Open Science
- Open Access
- Institutional Repository
- Library
- OAI-PMH
- Identity Federation
- Shibboleth
- Research Computing
- Scholarly Publishing
---
