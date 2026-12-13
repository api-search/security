---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: wryborg-com-changes-api-openapi.yml
  format: yaml
  label: Wryborg Changes API
  slug: wryborg-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-changes-api-openapi.yml
- filename: wryborg-com-entries-api-openapi.yml
  format: yaml
  label: Wryborg Entries API
  slug: wryborg-com-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-entries-api-openapi.yml
- filename: wryborg-com-meta-api-openapi.yml
  format: yaml
  label: Wryborg Meta API
  slug: wryborg-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-meta-api-openapi.yml
- filename: wryborg-com-recalls-api-openapi.yml
  format: yaml
  label: Wryborg Recalls API
  slug: wryborg-com-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-recalls-api-openapi.yml
- filename: wryborg-com-reference-api-openapi.yml
  format: yaml
  label: Wryborg Reference API
  slug: wryborg-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-reference-api-openapi.yml
- filename: wryborg-com-screening-api-openapi.yml
  format: yaml
  label: Wryborg Screening API
  slug: wryborg-com-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-screening-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Wryborg Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wryborg secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Wryborg
provider_slug: wryborg-com
scheme_count: 2
schemes:
- description: RapidAPI subscription key. Callers send it to the RapidAPI gateway. The origin instead checks the gateway's X-RapidAPI-Proxy-Secret and maps X-RapidAPI-Subscription to a plan.
  in: header
  name: RapidAPIKey
  parameter: X-RapidAPI-Key
  sources:
  - openapi/food-openapi.json
  type: apiKey
- description: 'Direct Wryborg key. When AUTHORIZE_SHARED_SECRET is set, wryborg-authorize 1.2.0 checks the key with central billing. A billing outage serves only keys validated in the last 60 seconds; every other key is 503. Otherwise API_KEYS or API_KEYS_FILE is used. Enforced on this server: a per-second rate limit (free 1, pro 5, ultra 10, mega 25) and a monthly quota (free 100, pro 10000, ultra 50000, mega 2'
  in: header
  name: ApiKey
  parameter: X-API-Key
  sources:
  - openapi/food-openapi.json
  type: apiKey
slug: wryborg-com-authentication
source_filename: wryborg-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: derived\nsource: openapi/food-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: RapidAPIKey\n  type: apiKey\n  in: header\n  parameter: X-RapidAPI-Key\n  description: RapidAPI subscription key. Callers send it to the RapidAPI gateway. The origin\n    instead checks the gateway's X-RapidAPI-Proxy-Secret and maps X-RapidAPI-Subscription to\n    a plan.\n  sources:\n  - openapi/food-openapi.json\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'Direct Wryborg key. When AUTHORIZE_SHARED_SECRET is set, wryborg-authorize 1.2.0\n    checks the key with central billing. A billing outage serves only keys validated in the\n    last 60 seconds; every other key is 503. Otherwise API_KEYS or API_KEYS_FILE is used. Enforced\n    on this server: a per-second rate limit (free 1, pro 5, ultra 10, mega 25) and a monthly\n    quota (free 100, pro 10000, ultra 50000, mega 2'\n  sources:\n\
  \  - openapi/food-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/wryborg-com/authentication/wryborg-com-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Compliance
- Screening
- Data
---
