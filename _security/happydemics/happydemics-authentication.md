---
anonymous_access: false
api_key_in: []
api_specs:
- filename: happydemics-openapi-generated.yml
  format: yaml
  label: Happydemics API
  slug: happydemics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happydemics/openapi/_ae-authored/happydemics-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Happydemics Authentication
name_suffix: Authentication
oauth_flows: []
overview: Happydemics declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Happydemics
provider_slug: happydemics
scheme_count: 1
schemes:
- evidence: To access secured endpoints of the API, you need to provide an API key in the header of each request.
  header: Authorization
  how_to_obtain: API keys are managed by your organization's admins under Settings → Organization → API keys and are issued in the form hdm_prod_… (production) or hdm_test_… (sandbox).
  location: header
  name: Authorization
  type: apiKey
slug: happydemics-authentication
source_filename: happydemics-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.happydemics.com/api/#description/accessing-api-keys
source_yaml: "generated: '2026-12-03'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.happydemics.com/api/#description/accessing-api-keys\nsources:\n- https://developer.happydemics.com/api/#description/accessing-api-keys\n- https://developer.happydemics.com/api/#description/what-an-api-key-can-see\n- https://developer.happydemics.com/api/#description/terminology\ndescription: Authentication\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: To access secured endpoints of the API, you need to provide an API key in the header of each request.\n  location: header\n  header: Authorization\n  how_to_obtain: API keys are managed by your organization's admins under Settings → Organization → API keys and are issued in the form hdm_prod_…\n    (production) or hdm_test_… (sandbox).\ndocs: https://developer.happydemics.com/api/#description/accessing-api-keys\n"
source_yaml_url: https://artifacts.apis.io/happydemics/authentication/happydemics-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Advertising
- Brand Metrics
- Real-Time
---
