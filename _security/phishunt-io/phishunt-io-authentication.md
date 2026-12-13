---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: phishunt-io-analyze-api-openapi.yml
  format: yaml
  label: phishunt Analyze API
  slug: phishunt-io-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-analyze-api-openapi.yml
- filename: phishunt-io-brands-api-openapi.yml
  format: yaml
  label: phishunt Brands API
  slug: phishunt-io-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-brands-api-openapi.yml
- filename: phishunt-io-campaigns-api-openapi.yml
  format: yaml
  label: phishunt Campaigns API
  slug: phishunt-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-campaigns-api-openapi.yml
- filename: phishunt-io-certs-api-openapi.yml
  format: yaml
  label: phishunt Certs API
  slug: phishunt-io-certs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-certs-api-openapi.yml
- filename: phishunt-io-domains-api-openapi.yml
  format: yaml
  label: phishunt Domains API
  slug: phishunt-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-domains-api-openapi.yml
- filename: phishunt-io-enrich-api-openapi.yml
  format: yaml
  label: phishunt Enrich API
  slug: phishunt-io-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-enrich-api-openapi.yml
- filename: phishunt-io-feed-csv-api-openapi.yml
  format: yaml
  label: phishunt Feed.csv API
  slug: phishunt-io-feed-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-feed-csv-api-openapi.yml
- filename: phishunt-io-feed-json-api-openapi.yml
  format: yaml
  label: phishunt Feed.json API
  slug: phishunt-io-feed-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-feed-json-api-openapi.yml
- filename: phishunt-io-feed-txt-api-openapi.yml
  format: yaml
  label: phishunt Feed.txt API
  slug: phishunt-io-feed-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-feed-txt-api-openapi.yml
- filename: phishunt-io-search-json-api-openapi.yml
  format: yaml
  label: phishunt Search.json API
  slug: phishunt-io-search-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-search-json-api-openapi.yml
- filename: phishunt-io-stix-api-openapi.yml
  format: yaml
  label: phishunt Stix API
  slug: phishunt-io-stix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-stix-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: phishunt Authentication
name_suffix: Authentication
oauth_flows: []
overview: phishunt secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: phishunt
provider_slug: phishunt-io
scheme_count: 1
schemes:
- description: Required only for `GET /api/v1/analyze/deep` — every other endpoint in this document is free and requires no authentication. Contact phishunt (see `info.contact`) for a token.
  in: header
  name: DeepAnalysisToken
  parameter: X-Phishunt-Deep-Token
  sources:
  - openapi/phishunt-io-openapi.yml
  type: apiKey
slug: phishunt-io-authentication
source_filename: phishunt-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/phishunt-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: DeepAnalysisToken\n  type: apiKey\n  in: header\n  parameter: X-Phishunt-Deep-Token\n  description: Required only for `GET /api/v1/analyze/deep` — every other endpoint in this document\n    is free and requires no authentication. Contact phishunt (see `info.contact`) for a token.\n  sources:\n  - openapi/phishunt-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/phishunt-io/authentication/phishunt-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Security
- Threat Intelligence
- Phishing
- Open Source
- Real-Time
- Community
---
