---
anonymous_access: false
api_key_in: []
api_specs:
- filename: minhos-ai-bookings-api-openapi.yml
  format: yaml
  label: minhOS Bookings API
  slug: minhos-ai-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minhos-ai/openapi/minhos-ai-bookings-api-openapi.yml
- filename: minhos-ai-brands-api-openapi.yml
  format: yaml
  label: minhOS Brands API
  slug: minhos-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minhos-ai/openapi/minhos-ai-brands-api-openapi.yml
- filename: minhos-ai-quotes-api-openapi.yml
  format: yaml
  label: minhOS Quotes API
  slug: minhos-ai-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minhos-ai/openapi/minhos-ai-quotes-api-openapi.yml
- filename: minhos-ai-trips-api-openapi.yml
  format: yaml
  label: minhOS Trips API
  slug: minhos-ai-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minhos-ai/openapi/minhos-ai-trips-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: minhOS Authentication
name_suffix: Authentication
oauth_flows: []
overview: minhOS secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: minhOS
provider_slug: minhos-ai
scheme_count: 1
schemes:
- bearerFormat: bkt_ + 43 URL-safe characters
  description: The booking token returned with a hold. It reads that hold's status and nothing else.
  name: bookingToken
  scheme: bearer
  sources:
  - openapi/minhos-ai-openapi.yml
  type: http
slug: minhos-ai-authentication
source_filename: minhos-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: derived\nsource: openapi/minhos-ai-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bookingToken\n  type: http\n  scheme: bearer\n  bearerFormat: bkt_ + 43 URL-safe characters\n  description: The booking token returned with a hold. It reads that hold's status and nothing\n    else.\n  sources:\n  - openapi/minhos-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/minhos-ai/authentication/minhos-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Travel
- Booking
---
