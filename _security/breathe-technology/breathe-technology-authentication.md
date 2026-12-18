---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Breathe Battery Technologies Authentication
name_suffix: Authentication
oauth_flows: []
overview: Breathe Battery Technologies declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Breathe Battery Technologies
provider_slug: breathe-technology
scheme_count: 1
schemes:
- description: The token is obtained and refreshed by the breathe_simulate client (BreatheSimulateModel.ensure_logged_in). Account registration goes through https://breathebatteries.com/knowledge-hub/simulate-trial/.
  evidence: ensure_logged_in () Checks if a valid token is available and refreshes it if necessary.
  scheme: client-managed bearer-style token (wire format undocumented)
  sources:
  - https://docs.breathebatteries.com/breathe-simulate-documentation/api_breathe_design_model/
  - https://github.com/BreatheBatteries/breathe_simulate
  type: token
slug: breathe-technology-authentication
source_filename: breathe-technology-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: searched\nsource: https://docs.breathebatteries.com/breathe-simulate-documentation/api_breathe_design_model/\ndocs: https://docs.breathebatteries.com/breathe-simulate-documentation/api_breathe_design_model/\nsummary: The docs cover only the Python client. Access needs registration (\"To use the Breathe Simulate API, you must register for a free trial\", from the breathe_simulate README). The client holds a token. ensure_logged_in() \"Checks if a valid token is available and refreshes it if necessary.\" The docs do not describe the HTTP auth scheme, token type, header or login flow, and no OpenAPI securityScheme exists.\nschemes:\n- type: token\n  scheme: client-managed bearer-style token (wire format undocumented)\n  description: The token is obtained and refreshed by the breathe_simulate client (BreatheSimulateModel.ensure_logged_in). Account registration goes through https://breathebatteries.com/knowledge-hub/simulate-trial/.\n  evidence:\
  \ ensure_logged_in () Checks if a valid token is available and refreshes it if necessary.\n  sources:\n  - https://docs.breathebatteries.com/breathe-simulate-documentation/api_breathe_design_model/\n  - https://github.com/BreatheBatteries/breathe_simulate\n"
source_yaml_url: https://artifacts.apis.io/breathe-technology/authentication/breathe-technology-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Batteries
- Battery Management
- Battery Simulation
- Electric Vehicles
- Energy
- Physics-Based Modelling
- Charging
---
