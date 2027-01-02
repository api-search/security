---
anonymous_access: false
api_key_in: []
api_specs:
- filename: action-target-net-range-info-api-openapi.yml
  format: yaml
  label: Action Target Range Info API
  slug: action-target-net-range-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/action-target-net/openapi/action-target-net-range-info-api-openapi.yml
- filename: action-target-net-sessions-api-openapi.yml
  format: yaml
  label: Action Target Sessions API
  slug: action-target-net-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/action-target-net/openapi/action-target-net-sessions-api-openapi.yml
auth_types:
- apiKey
description: Authentication
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Action Target Authentication
name_suffix: Authentication
oauth_flows: []
overview: Action Target secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Action Target
provider_slug: action-target-net
scheme_count: 2
schemes:
- evidence: 'All gateway endpoints require two headers: token : Range Server authentication token (UUID format) range-id : Range identifier (UUID format)'
  header: token
  how_to_obtain: Provided in onboarding email; contact Action Target if not received.
  location: header
  name: token
  type: apiKey
- evidence: 'All gateway endpoints require two headers: token : Range Server authentication token (UUID format) range-id : Range identifier (UUID format)'
  header: range-id
  how_to_obtain: Provided in onboarding email; contact Action Target if not received.
  location: header
  name: range-id
  type: apiKey
slug: action-target-net-authentication
source_filename: action-target-net-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.action-target.net/docs/getting-started/
source_yaml: "generated: '2026-12-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.action-target.net/docs/getting-started/\nsources:\n- https://docs.action-target.net/docs/getting-started/\n- https://docs.action-target.net/docs/getting-started/\n- https://docs.action-target.net/docs/getting-started/\n- https://docs.action-target.net/docs/getting-started/\ndescription: Authentication\nschemes:\n- type: apiKey\n  name: token\n  evidence: 'All gateway endpoints require two headers: token : Range Server authentication token (UUID format) range-id : Range identifier (UUID\n    format)'\n  location: header\n  header: token\n  how_to_obtain: Provided in onboarding email; contact Action Target if not received.\n- type: apiKey\n  name: range-id\n  evidence: 'All gateway endpoints require two headers: token : Range Server authentication token (UUID format) range-id : Range identifier (UUID\n    format)'\n  location: header\n  header: range-id\n  how_to_obtain:\
  \ Provided in onboarding email; contact Action Target if not received.\ndocs: https://docs.action-target.net/docs/getting-started/\n"
source_yaml_url: https://artifacts.apis.io/action-target-net/authentication/action-target-net-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Shooting Ranges
- Point of Sale
- Range Management
- IoT
- Sessions
- Webhooks
- Integrations
---
