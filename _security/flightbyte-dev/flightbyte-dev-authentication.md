---
anonymous_access: false
api_key_in: []
api_specs:
- filename: flightbyte-dev-countries-api-openapi.yml
  format: yaml
  label: FlightByte Countries API
  slug: flightbyte-dev-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightbyte-dev/openapi/flightbyte-dev-countries-api-openapi.yml
- filename: flightbyte-dev-flights-api-openapi.yml
  format: yaml
  label: FlightByte Flights API
  slug: flightbyte-dev-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightbyte-dev/openapi/flightbyte-dev-flights-api-openapi.yml
- filename: flightbyte-dev-subscriptions-api-openapi.yml
  format: yaml
  label: FlightByte Subscriptions API
  slug: flightbyte-dev-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightbyte-dev/openapi/flightbyte-dev-subscriptions-api-openapi.yml
auth_types: []
description: Authentication uses an API key.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FlightByte Authentication
name_suffix: Authentication
oauth_flows: []
overview: FlightByte declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: FlightByte
provider_slug: flightbyte-dev
scheme_count: 2
schemes:
- evidence: 'Every request carries your key in the `x-api-key` header. `Authorization: Bearer <key>` is accepted too.'
  header: x-api-key
  how_to_obtain: A free key comes from signing up; paid plans are issued from the request form.
  location: header
  name: API Key
  type: apiKey
- evidence: 'Every request carries your key in the `x-api-key` header. `Authorization: Bearer <key>` is accepted too.'
  header: Authorization
  how_to_obtain: A free key comes from signing up; paid plans are issued from the request form.
  location: header
  name: Bearer Token
  type: http-bearer
slug: flightbyte-dev-authentication
source_filename: flightbyte-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://flightbyte.dev/docs/authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://flightbyte.dev/docs/authentication.md\nsources:\n- https://flightbyte.dev/docs/authentication.md\n- https://flightbyte.dev/docs/authentication\n- https://flightbyte.dev/docs/reference/subscriptions/rotate-secret\n- https://flightbyte.dev/docs/quickstart.md\ndescription: Authentication uses an API key.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Every request carries your key in the `x-api-key` header. `Authorization: Bearer <key>` is accepted too.'\n  location: header\n  header: x-api-key\n  how_to_obtain: A free key comes from signing up; paid plans are issued from the request form.\n- type: http-bearer\n  name: Bearer Token\n  evidence: 'Every request carries your key in the `x-api-key` header. `Authorization: Bearer <key>` is accepted too.'\n  location: header\n  header: Authorization\n  how_to_obtain: A free key comes from signing up; paid plans are issued\
  \ from the request form.\ndocs: https://flightbyte.dev/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/flightbyte-dev/authentication/flightbyte-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Flights
- Webhook
- Aviation
---
