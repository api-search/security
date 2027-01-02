---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: apibase-lt-account-api-openapi.yml
  format: yaml
  label: apibase.lt Account API
  slug: apibase-lt-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-account-api-openapi.yml
- filename: apibase-lt-kreipinys-api-openapi.yml
  format: yaml
  label: apibase.lt Kreipinys API
  slug: apibase-lt-kreipinys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-kreipinys-api-openapi.yml
- filename: apibase-lt-linksniai-api-openapi.yml
  format: yaml
  label: apibase.lt Linksniai API
  slug: apibase-lt-linksniai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-linksniai-api-openapi.yml
- filename: apibase-lt-masinis-api-openapi.yml
  format: yaml
  label: apibase.lt Masinis API
  slug: apibase-lt-masinis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-masinis-api-openapi.yml
- filename: apibase-lt-raktas-api-openapi.yml
  format: yaml
  label: apibase.lt Raktas API
  slug: apibase-lt-raktas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-raktas-api-openapi.yml
- filename: apibase-lt-reference-api-openapi.yml
  format: yaml
  label: apibase.lt Reference API
  slug: apibase-lt-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-reference-api-openapi.yml
- filename: apibase-lt-status-api-openapi.yml
  format: yaml
  label: apibase.lt Status API
  slug: apibase-lt-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-status-api-openapi.yml
- filename: apibase-lt-tenders-api-openapi.yml
  format: yaml
  label: apibase.lt Tenders API
  slug: apibase-lt-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-tenders-api-openapi.yml
- filename: apibase-lt-tikrinti-api-openapi.yml
  format: yaml
  label: apibase.lt Tikrinti API
  slug: apibase-lt-tikrinti-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-tikrinti-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: apibase.lt Authentication
name_suffix: Authentication
oauth_flows: []
overview: apibase.lt secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: apibase.lt
provider_slug: apibase-lt
scheme_count: 2
schemes:
- in: header
  name: ApiKey
  parameter: X-Api-Key
  sources:
  - openapi/apibase-lt-pirkimai-openapi.yml
  - openapi/apibase-lt-vardai-openapi.yml
  type: apiKey
- name: Bearer
  scheme: bearer
  sources:
  - openapi/apibase-lt-pirkimai-openapi.yml
  type: http
slug: apibase-lt-authentication
source_filename: apibase-lt-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://apibase.lt/pirkimai/api/ ; https://apibase.lt/vardai/api/ ; openapi/apibase-lt-pirkimai-openapi.yml, openapi/apibase-lt-vardai-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  sources:\n  - openapi/apibase-lt-pirkimai-openapi.yml\n  - openapi/apibase-lt-vardai-openapi.yml\n- name: Bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/apibase-lt-pirkimai-openapi.yml\ndocs: https://apibase.lt/pirkimai/api/\nkey_prefixes:\n  procurement: vp_\n  names: vl_\nnotes: 'Procurement keys may be sent as X-Api-Key: vp_..., Authorization: Bearer vp_..., or the ?key=vp_... query parameter (docs: \"Raktas siunčiamas antraštėje X-Api-Key: vp_… , arba Authorization: Bearer vp_… , arba parametru ?key=vp_…\"). Names keys as X-Api-Key: vl_... or Authorization: Bearer vl_.... Free keys are issued by e-mail with no\
  \ card. Anonymous calls are allowed on a per-IP daily quota. The company-details API takes a Pro key in X-Api-Key for search and bulk (llms.txt).'\ndocs_additional:\n- https://apibase.lt/vardai/api/\n"
source_yaml_url: https://artifacts.apis.io/apibase-lt/authentication/apibase-lt-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Public Procurement
- Tenders
- Government Data
- Lithuania
- Natural Language Processing
- Company Data
- MCP
- Open Data
---
