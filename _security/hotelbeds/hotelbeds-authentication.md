---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: hotelbeds-activities-api-openapi.yml
  format: yaml
  label: Hotelbeds Activities API
  slug: hotelbeds-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelbeds/openapi/hotelbeds-activities-api-openapi.yml
- filename: hotelbeds-booking-api-openapi.yml
  format: yaml
  label: Hotelbeds Booking API
  slug: hotelbeds-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelbeds/openapi/hotelbeds-booking-api-openapi.yml
- filename: hotelbeds-cache-api-openapi.yml
  format: yaml
  label: Hotelbeds Cache API
  slug: hotelbeds-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelbeds/openapi/hotelbeds-cache-api-openapi.yml
- filename: hotelbeds-content-api-openapi.yml
  format: yaml
  label: Hotelbeds Content API
  slug: hotelbeds-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelbeds/openapi/hotelbeds-content-api-openapi.yml
- filename: hotelbeds-transfers-api-openapi.yml
  format: yaml
  label: Hotelbeds Transfers API
  slug: hotelbeds-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelbeds/openapi/hotelbeds-transfers-api-openapi.yml
- filename: hotelbeds-activities-portfolio-api-openapi.yml
  format: yaml
  label: Hotelbeds Activities portfolio API
  slug: hotelbeds-activities-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelbeds/openapi/hotelbeds-activities-portfolio-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Hotelbeds Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hotelbeds secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Hotelbeds
provider_slug: hotelbeds
scheme_count: 2
schemes:
- description: Your APItude API key, issued per API suite (Hotel, Activities, Transfers).
  in: header
  name: ApiKeyAuth
  parameter: Api-key
  sources:
  - openapi/hotelbeds-openapi.yml
  type: apiKey
- description: SHA256 hash, in hexadecimal, of the concatenation of the API key, the shared secret, and the current Unix timestamp in seconds.
  in: header
  name: SignatureAuth
  parameter: X-Signature
  sources:
  - openapi/hotelbeds-openapi.yml
  type: apiKey
slug: hotelbeds-authentication
source_filename: hotelbeds-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/hotelbeds-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Api-key\n  description: Your APItude API key, issued per API suite (Hotel, Activities, Transfers).\n  sources:\n  - openapi/hotelbeds-openapi.yml\n- name: SignatureAuth\n  type: apiKey\n  in: header\n  parameter: X-Signature\n  description: SHA256 hash, in hexadecimal, of the concatenation of the API key, the shared\n    secret, and the current Unix timestamp in seconds.\n  sources:\n  - openapi/hotelbeds-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/hotelbeds/authentication/hotelbeds-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Travel
- Hotels
- Bedbank
- Accommodation
- Booking
---
