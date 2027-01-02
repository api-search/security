---
anonymous_access: false
api_key_in: []
api_specs:
- filename: runcycles-io-balances-api-openapi.yml
  format: yaml
  label: Cycles — Budget Authority for AI Agents Balances API
  slug: runcycles-io-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcycles-io/openapi/runcycles-io-balances-api-openapi.yml
- filename: runcycles-io-decisions-api-openapi.yml
  format: yaml
  label: Cycles — Budget Authority for AI Agents Decisions API
  slug: runcycles-io-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcycles-io/openapi/runcycles-io-decisions-api-openapi.yml
- filename: runcycles-io-events-api-openapi.yml
  format: yaml
  label: Cycles — Budget Authority for AI Agents Events API
  slug: runcycles-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcycles-io/openapi/runcycles-io-events-api-openapi.yml
- filename: runcycles-io-evidence-api-openapi.yml
  format: yaml
  label: Cycles — Budget Authority for AI Agents Evidence API
  slug: runcycles-io-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcycles-io/openapi/runcycles-io-evidence-api-openapi.yml
- filename: runcycles-io-reservations-api-openapi.yml
  format: yaml
  label: Cycles — Budget Authority for AI Agents Reservations API
  slug: runcycles-io-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcycles-io/openapi/runcycles-io-reservations-api-openapi.yml
auth_types: []
description: Authentication schemes for Cycles
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Cycles — Budget Authority for AI Agents Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cycles — Budget Authority for AI Agents declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Cycles — Budget Authority for AI Agents
provider_slug: runcycles-io
scheme_count: 2
schemes:
- evidence: The Cycles server authenticates requests using the X-Cycles-API-Key header.
  header: X-Cycles-API-Key
  how_to_obtain: API keys are created via the Cycles Admin interface (POST /v1/admin/api-keys).
  location: header
  name: X-Cycles-API-Key
  type: apiKey
- evidence: Operator endpoints require the server-configured X-Admin-API-Key instead.
  header: X-Admin-API-Key
  how_to_obtain: Admin keys are provisioned by the Cycles system administrator.
  location: header
  name: X-Admin-API-Key
  type: apiKey
slug: runcycles-io-authentication
source_filename: runcycles-io-authentication.yml
source_heading: Authentication Profile
source_url: https://runcycles.io/how-to/api-key-management-in-cycles
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://runcycles.io/how-to/api-key-management-in-cycles\nsources:\n- https://runcycles.io/how-to/api-key-management-in-cycles\n- https://runcycles.io/protocol/authentication-tenancy-and-api-keys-in-cycles\n- https://runcycles.io/protocol/understanding-units-in-cycles-usd-microcents-tokens-credits-and-risk-points\n- https://runcycles.io/quickstart/what-is-cycles\ndescription: Authentication schemes for Cycles\nschemes:\n- type: apiKey\n  name: X-Cycles-API-Key\n  evidence: The Cycles server authenticates requests using the X-Cycles-API-Key header.\n  location: header\n  header: X-Cycles-API-Key\n  how_to_obtain: API keys are created via the Cycles Admin interface (POST /v1/admin/api-keys).\n- type: apiKey\n  name: X-Admin-API-Key\n  evidence: Operator endpoints require the server-configured X-Admin-API-Key instead.\n  location: header\n  header: X-Admin-API-Key\n  how_to_obtain:\
  \ Admin keys are provisioned by the Cycles system administrator.\ndocs: https://runcycles.io/how-to/api-key-management-in-cycles\n"
source_yaml_url: https://artifacts.apis.io/runcycles-io/authentication/runcycles-io-authentication.yml
summary_line: 2 schemes
tags:
- AI
- Runtime
- Budgeting
- OpenSource
- AutonomousAgents
---
