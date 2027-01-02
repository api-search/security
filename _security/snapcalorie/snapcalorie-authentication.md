---
anonymous_access: false
api_key_in: []
api_specs:
- filename: snapcalorie-openapi-generated.yml
  format: yaml
  label: SnapCalorie API
  slug: snapcalorie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapcalorie/openapi/_ae-authored/snapcalorie-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SnapCalorie Authentication
name_suffix: Authentication
oauth_flows: []
overview: SnapCalorie declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SnapCalorie
provider_slug: snapcalorie
scheme_count: 1
schemes:
- description: The API key for authentication (required). Passed as the key query parameter on GET requests, or as the key field of the JSON body on PUT requests (per the documented Python sample).
  evidence:
  - https://snapcalorie.github.io/docs/analysis
  - https://snapcalorie.github.io/docs/nutrition
  - https://snapcalorie.github.io/docs/upc
  - https://snapcalorie.github.io/docs/usage
  in: query
  name: apiKey
  parameter: key
  type: apiKey
slug: snapcalorie-authentication
source_filename: snapcalorie-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://snapcalorie.github.io/docs/analysis\ndocs: https://snapcalorie.github.io/docs/analysis\nschemes:\n- name: apiKey\n  type: apiKey\n  in: query\n  parameter: key\n  description: \"The API key for authentication (required). Passed as the key query parameter on GET requests, or as the key field of the JSON body on PUT requests (per the documented Python sample).\"\n  evidence:\n  - https://snapcalorie.github.io/docs/analysis\n  - https://snapcalorie.github.io/docs/nutrition\n  - https://snapcalorie.github.io/docs/upc\n  - https://snapcalorie.github.io/docs/usage\nissuance: \"In order to be issued an API key and start making requests against the SnapCalorie API you must purchase a subscription at the link below. Your API key will be emailed to the address provided during checkout.\"\nissuance_source: https://snapcalorie.github.io/docs/pricing\nsignup: https://buy.stripe.com/eVa02xepj4Tyfh65kF\nunauthorized_response: '{\"\
  code\": 401, \"text\": \"Unauthorized\"}'\nnote: No OAuth, scopes or bearer tokens are documented; the API key is the only credential.\n"
source_yaml_url: https://artifacts.apis.io/snapcalorie/authentication/snapcalorie-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Nutrition
- Food
- Health
- Computer Vision
- Artificial Intelligence
- Calorie Tracking
---
