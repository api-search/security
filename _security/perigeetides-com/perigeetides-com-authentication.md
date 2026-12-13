---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: perigeetides-com-astronomy-api-openapi.yml
  format: yaml
  label: Perigee Tides Astronomy API
  slug: perigeetides-com-astronomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-astronomy-api-openapi.yml
- filename: perigeetides-com-coast-api-openapi.yml
  format: yaml
  label: Perigee Tides Coast API
  slug: perigeetides-com-coast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-coast-api-openapi.yml
- filename: perigeetides-com-decisions-api-openapi.yml
  format: yaml
  label: Perigee Tides Decisions API
  slug: perigeetides-com-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-decisions-api-openapi.yml
- filename: perigeetides-com-observations-api-openapi.yml
  format: yaml
  label: Perigee Tides Observations API
  slug: perigeetides-com-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-observations-api-openapi.yml
- filename: perigeetides-com-platform-api-openapi.yml
  format: yaml
  label: Perigee Tides Platform API
  slug: perigeetides-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-platform-api-openapi.yml
- filename: perigeetides-com-stations-api-openapi.yml
  format: yaml
  label: Perigee Tides Stations API
  slug: perigeetides-com-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-stations-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Perigee Tides Authentication
name_suffix: Authentication
oauth_flows: []
overview: Perigee Tides secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Perigee Tides
provider_slug: perigeetides-com
scheme_count: 2
schemes:
- bearerFormat: pg_live_…
  description: Preferred. Send a scoped Perigee API credential.
  name: ApiKeyBearer
  scheme: bearer
  sources:
  - openapi/perigeetides-com-openapi.json
  type: http
- description: Alternative for clients that cannot set Bearer auth.
  in: header
  name: ApiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/perigeetides-com-openapi.json
  type: apiKey
slug: perigeetides-com-authentication
source_filename: perigeetides-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/perigeetides-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyBearer\n  type: http\n  scheme: bearer\n  bearerFormat: pg_live_…\n  description: Preferred. Send a scoped Perigee API credential.\n  sources:\n  - openapi/perigeetides-com-openapi.json\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Alternative for clients that cannot set Bearer auth.\n  sources:\n  - openapi/perigeetides-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/perigeetides-com/authentication/perigeetides-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Tides
- NOAA
- Marine Weather
---
