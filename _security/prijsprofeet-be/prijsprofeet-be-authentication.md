---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: prijsprofeet-be-openapi.yml
  format: yaml
  label: PrijsProfeet API
  slug: prijsprofeet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-be/openapi/prijsprofeet-be-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PrijsProfeet Authentication
name_suffix: Authentication
oauth_flows: []
overview: PrijsProfeet secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PrijsProfeet
provider_slug: prijsprofeet-be
scheme_count: 1
schemes:
- description: Partner key, sent as the `X-API-Key` header. Required on the endpoints marked with a lock; most of those also need a paid plan (trial, pro or business). Optional everywhere else — the Gratis tier needs no key — but sending it raises your rate limit from the anonymous per-endpoint caps to your plan's. An unknown key on an optional endpoint is served as keyless, with an `X-PrijsProfeet-Notice` heade
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/prijsprofeet-be-openapi.yml
  - openapi/prijsprofeet-be.json
  type: apiKey
slug: prijsprofeet-be-authentication
source_filename: prijsprofeet-be-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/prijsprofeet-be-openapi.yml, openapi/prijsprofeet-be.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Partner key, sent as the `X-API-Key` header. Required on the endpoints marked\n    with a lock; most of those also need a paid plan (trial, pro or business). Optional everywhere\n    else — the Gratis tier needs no key — but sending it raises your rate limit from the anonymous\n    per-endpoint caps to your plan's. An unknown key on an optional endpoint is served as keyless,\n    with an `X-PrijsProfeet-Notice` heade\n  sources:\n  - openapi/prijsprofeet-be-openapi.yml\n  - openapi/prijsprofeet-be.json\n"
source_yaml_url: https://artifacts.apis.io/prijsprofeet-be/authentication/prijsprofeet-be-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Price Comparison
- Groceries
- Belgium
- Netherlands
- Germany
---
