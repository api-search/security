---
anonymous_access: false
api_key_in: []
api_specs:
- filename: viatovia-booking-api-api-openapi.yml
  format: yaml
  label: ViaToVia Booking API
  slug: viatovia-booking-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viatovia/openapi/viatovia-booking-api-api-openapi.yml
- filename: viatovia-bookings-api-openapi.yml
  format: yaml
  label: ViaToVia Bookings API
  slug: viatovia-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viatovia/openapi/viatovia-bookings-api-openapi.yml
- filename: viatovia-reference-data-api-openapi.yml
  format: yaml
  label: ViaToVia Reference data API
  slug: viatovia-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viatovia/openapi/viatovia-reference-data-api-openapi.yml
auth_types: []
description: Send the API key as a Bearer token in the Authorization header on every ViaToVia API call.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ViaToVia Authentication
name_suffix: Authentication
oauth_flows: []
overview: ViaToVia declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ViaToVia
provider_slug: viatovia
scheme_count: 1
schemes:
- evidence: 'Send it as Authorization: Bearer <key> on every ViaToVia API call.'
  header: Authorization
  how_to_obtain: Create a sandbox key from the ViaToVia Developer Portal.
  location: header
  name: Bearer
  type: http-bearer
slug: viatovia-authentication
source_filename: viatovia-authentication.yml
source_heading: Authentication Profile
source_url: https://viatovia.com/developers/fleet-getting-started
source_yaml: "generated: '2026-12-04'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://viatovia.com/developers/fleet-getting-started\nsources:\n- https://viatovia.com/developers/fleet-getting-started\ndescription: Send the API key as a Bearer token in the Authorization header on every ViaToVia API call.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send it as Authorization: Bearer <key> on every ViaToVia API call.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a sandbox key from the ViaToVia Developer Portal.\ndocs: https://viatovia.com/developers/fleet-getting-started\n"
source_yaml_url: https://artifacts.apis.io/viatovia/authentication/viatovia-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Transportation
- Marketplace
- Travel
- Booking
---
