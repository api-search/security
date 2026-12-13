---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vistalink-com-account-api-openapi.yml
  format: yaml
  label: VistaLink Account API
  slug: vistalink-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistalink-com/openapi/vistalink-com-account-api-openapi.yml
- filename: vistalink-com-guests-api-openapi.yml
  format: yaml
  label: VistaLink Guests API
  slug: vistalink-com-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistalink-com/openapi/vistalink-com-guests-api-openapi.yml
- filename: vistalink-com-hotels-api-openapi.yml
  format: yaml
  label: VistaLink Hotels API
  slug: vistalink-com-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistalink-com/openapi/vistalink-com-hotels-api-openapi.yml
- filename: vistalink-com-sessions-api-openapi.yml
  format: yaml
  label: VistaLink Sessions API
  slug: vistalink-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistalink-com/openapi/vistalink-com-sessions-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: VistaLink Authentication
name_suffix: Authentication
oauth_flows: []
overview: VistaLink declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: VistaLink
provider_slug: vistalink-com
scheme_count: 1
schemes:
- evidence: Every call except the OpenAPI document and health carries a bearer key.
  header: Authorization
  how_to_obtain: Create and revoke keys in the dashboard; keys are prefixed with vl_live_… or vl_test_…
  location: header
  name: Bearer
  type: http-bearer
slug: vistalink-com-authentication
source_filename: vistalink-com-authentication.yml
source_heading: Authentication Profile
source_url: https://vistalink.com/developers/docs/authentication
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vistalink.com/developers/docs/authentication\nsources:\n- https://vistalink.com/developers/docs/authentication\n- https://vistalink.com/developers/onboarding\n- https://vistalink.com/developers/docs/quick-start\n- https://vistalink.com/developers/docs/mcp\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Every call except the OpenAPI document and health carries a bearer key.\n  location: header\n  header: Authorization\n  how_to_obtain: Create and revoke keys in the dashboard; keys are prefixed with vl_live_… or vl_test_…\nnote: No OAuth2, apiKey, or other authentication schemes are documented.\ndocs: https://vistalink.com/developers/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/vistalink-com/authentication/vistalink-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Hospitality
- Travel
- Hotel Search
- Booking
---
