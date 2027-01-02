---
anonymous_access: false
api_key_in: []
api_specs:
- filename: iip-co-il-company-api-openapi.yml
  format: yaml
  label: Aqua Flow Company API
  slug: iip-co-il-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iip-co-il/openapi/iip-co-il-company-api-openapi.yml
- filename: iip-co-il-contact-requests-api-openapi.yml
  format: yaml
  label: Aqua Flow Contact Requests API
  slug: iip-co-il-contact-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iip-co-il/openapi/iip-co-il-contact-requests-api-openapi.yml
- filename: iip-co-il-search-api-openapi.yml
  format: yaml
  label: Aqua Flow Search API
  slug: iip-co-il-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iip-co-il/openapi/iip-co-il-search-api-openapi.yml
- filename: iip-co-il-services-api-openapi.yml
  format: yaml
  label: Aqua Flow Services API
  slug: iip-co-il-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iip-co-il/openapi/iip-co-il-services-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Aqua Flow Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Aqua Flow secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Aqua Flow
provider_slug: iip-co-il
scheme_count: 1
schemes:
- flows:
  - flow: clientCredentials
    scopes: 2
    tokenUrl: https://iip.co.il/oauth/token
  name: oauth2
  sources:
  - openapi/iip-co-il-openapi.json
  type: oauth2
slug: iip-co-il-authentication
source_filename: iip-co-il-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: derived\nsource: openapi/iip-co-il-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://iip.co.il/oauth/token\n    scopes: 2\n  sources:\n  - openapi/iip-co-il-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/iip-co-il/authentication/iip-co-il-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Water
- Filtration
- UV
- Israeli
---
