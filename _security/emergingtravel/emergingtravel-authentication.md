---
anonymous_access: false
api_key_in: []
api_specs:
- filename: emergingtravel-openapi-generated.yml
  format: yaml
  label: Emergingtravel API
  slug: emergingtravel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emergingtravel/openapi/_ae-authored/emergingtravel-openapi-generated.yml
auth_types: []
description: Authentication is performed using HTTP Basic authentication.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Emergingtravel Authentication
name_suffix: Authentication
oauth_flows: []
overview: Emergingtravel declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Emergingtravel
provider_slug: emergingtravel
scheme_count: 1
schemes:
- evidence: curl --user '<KEY_ID>:<API_KEY>' 'https://api.payota.net/api/public/v1/manage/init_partners'
  header: Authorization
  location: header
  name: Basic Auth
  type: http-basic
slug: emergingtravel-authentication
source_filename: emergingtravel-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.emergingtravel.com/docs/b2b-api/booking/create-credit-card-token/
source_yaml: "generated: '2026-12-01'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.emergingtravel.com/docs/b2b-api/booking/create-credit-card-token/\nsources:\n- https://docs.emergingtravel.com/docs/b2b-api/booking/create-credit-card-token/\n- https://docs.emergingtravel.com/docs/affiliate-api/booking/create-credit-card-token/\n- https://docs.emergingtravel.com/docs/b2b-api/booking/create-credit-card-token/\n- https://docs.emergingtravel.com/docs/affiliate-api/booking/create-credit-card-token/\ndescription: Authentication is performed using HTTP Basic authentication.\nschemes:\n- type: http-basic\n  name: Basic Auth\n  evidence: curl --user '<KEY_ID>:<API_KEY>' 'https://api.payota.net/api/public/v1/manage/init_partners'\n  location: header\n  header: Authorization\ndocs: https://docs.emergingtravel.com/docs/b2b-api/booking/create-credit-card-token/\n"
source_yaml_url: https://artifacts.apis.io/emergingtravel/authentication/emergingtravel-authentication.yml
summary_line: 1 scheme
tags:
- Travel
- Technology
- Booking
- B2B
- Consumer
---
