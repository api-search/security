---
anonymous_access: false
api_key_in: []
api_specs:
- filename: timetocargo-com-companies-api-openapi.yml
  format: yaml
  label: TimeToCargo Companies API
  slug: timetocargo-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-companies-api-openapi.yml
- filename: timetocargo-com-shipments-api-openapi.yml
  format: yaml
  label: TimeToCargo Shipments API
  slug: timetocargo-com-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-shipments-api-openapi.yml
- filename: timetocargo-com-tracking-api-openapi.yml
  format: yaml
  label: TimeToCargo Tracking API
  slug: timetocargo-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-tracking-api-openapi.yml
- filename: timetocargo-com-tracking-batch-api-openapi.yml
  format: yaml
  label: TimeToCargo Tracking Batch API
  slug: timetocargo-com-tracking-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-tracking-batch-api-openapi.yml
- filename: timetocargo-com-webhooks-api-openapi.yml
  format: yaml
  label: TimeToCargo Webhooks API
  slug: timetocargo-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-webhooks-api-openapi.yml
- filename: timetocargo-com-api-key-api-openapi.yml
  format: yaml
  label: TimeToCargo API Key API
  slug: timetocargo-com-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-api-key-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TimeToCargo Authentication
name_suffix: Authentication
oauth_flows: []
overview: TimeToCargo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TimeToCargo
provider_slug: timetocargo-com
scheme_count: 1
schemes:
- evidence: Include a valid API key in the api_key query parameter.
  how_to_obtain: Create a key in your TimeToCargo account.
  location: query
  name: api_key
  type: apiKey
slug: timetocargo-com-authentication
source_filename: timetocargo-com-authentication.yml
source_heading: Authentication Profile
source_url: https://timetocargo.com/docs/tracking/authentication
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://timetocargo.com/docs/tracking/authentication\nsources:\n- https://timetocargo.com/docs/tracking/authentication\n- https://timetocargo.com/docs/tracking\n- https://timetocargo.com/docs/tracking/migration/project44\n- https://timetocargo.com/docs/tracking/api-reference/apikey/ApiKeyV2Controller_getApiKeyInfo_v2\ndescription: Authentication\nschemes:\n- type: apiKey\n  name: api_key\n  evidence: Include a valid API key in the api_key query parameter.\n  location: query\n  how_to_obtain: Create a key in your TimeToCargo account.\ndocs: https://timetocargo.com/docs/tracking/authentication\n"
source_yaml_url: https://artifacts.apis.io/timetocargo-com/authentication/timetocargo-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Logistics
- Container Tracking
- Freight Visibility
---
