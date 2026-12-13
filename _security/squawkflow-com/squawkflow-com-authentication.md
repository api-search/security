---
anonymous_access: false
api_key_in: []
api_specs:
- filename: squawkflow-com-public-api-v1-api-openapi.yml
  format: yaml
  label: SquawkFlow Public API v1 API
  slug: squawkflow-com-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squawkflow-com/openapi/squawkflow-com-public-api-v1-api-openapi.yml
auth_types: []
description: SquawkFlow API authentication
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SquawkFlow Authentication
name_suffix: Authentication
oauth_flows: []
overview: SquawkFlow declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SquawkFlow
provider_slug: squawkflow-com
scheme_count: 2
schemes:
- evidence: Keys issued before signup was paused still authenticate through the X-API-Key header and carry 10,000 requests per day, in a fixed window that resets at UTC midnight.
  header: X-API-Key
  how_to_obtain: Existing API keys were issued before signup was paused; no new keys are being issued.
  location: header
  name: X-API-Key
  type: apiKey
- evidence: The ?key= query parameter also works, but headers keep credentials out of URLs and logs.
  how_to_obtain: Existing API keys were issued before signup was paused; no new keys are being issued.
  location: query
  name: key
  type: apiKey
slug: squawkflow-com-authentication
source_filename: squawkflow-com-authentication.yml
source_heading: Authentication Profile
source_url: https://squawkflow.com/docs
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://squawkflow.com/docs\nsources:\n- https://squawkflow.com/docs\ndescription: SquawkFlow API authentication\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: Keys issued before signup was paused still authenticate through the X-API-Key header and carry 10,000 requests per day, in a fixed\n    window that resets at UTC midnight.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Existing API keys were issued before signup was paused; no new keys are being issued.\n- type: apiKey\n  name: key\n  evidence: The ?key= query parameter also works, but headers keep credentials out of URLs and logs.\n  location: query\n  how_to_obtain: Existing API keys were issued before signup was paused; no new keys are being issued.\nnote: Anonymous requests require no authentication and are limited to 60 requests per hour per IP.\ndocs: https://squawkflow.com/docs\n"
source_yaml_url: https://artifacts.apis.io/squawkflow-com/authentication/squawkflow-com-authentication.yml
summary_line: 2 schemes
tags:
- Finance
- Trading
- Options
- Artificial Intelligence
- Market Data
---
