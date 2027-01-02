---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lanesurf-openapi.yml
  format: yaml
  label: Lanesurf Agent API
  slug: lanesurf-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lanesurf/openapi/lanesurf-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Lanesurf Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lanesurf declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Lanesurf
provider_slug: lanesurf
scheme_count: 1
schemes:
- evidence: 'A Lanesurf API key looks like `ls_live_…` and is sent as `Authorization: Bearer ls_live_…`.'
  header: Authorization
  how_to_obtain: Get an API key via the signup flow (POST /v1/signup then POST /v1/signup/{signup_id}/verify).
  location: header
  name: Bearer
  type: http-bearer
slug: lanesurf-authentication
source_filename: lanesurf-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.lanesurf.com/authentication.md
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.lanesurf.com/authentication.md\nsources:\n- https://docs.lanesurf.com/authentication.md\n- https://docs.lanesurf.com/api-keys.md\n- https://docs.lanesurf.com/api-reference/authentication/start-signup-carrier-or-broker.md\n- https://docs.lanesurf.com/api-reference/authentication/finish-signup-with-the-code.md\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'A Lanesurf API key looks like `ls_live_…` and is sent as `Authorization: Bearer ls_live_…`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Get an API key via the signup flow (POST /v1/signup then POST /v1/signup/{signup_id}/verify).\ndocs: https://docs.lanesurf.com/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/lanesurf/authentication/lanesurf-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Freight
- Logistics
- Brokerage
---
