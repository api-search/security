---
anonymous_access: false
api_key_in: []
api_specs:
- filename: penelope-health-health-checks-api-openapi.yml
  format: yaml
  label: Penelope Health Health checks API
  slug: penelope-health-health-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penelope-health/openapi/penelope-health-health-checks-api-openapi.yml
- filename: penelope-health-insurance-plans-api-openapi.yml
  format: yaml
  label: Penelope Health Insurance plans API
  slug: penelope-health-insurance-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penelope-health/openapi/penelope-health-insurance-plans-api-openapi.yml
- filename: penelope-health-policies-api-openapi.yml
  format: yaml
  label: Penelope Health Policies API
  slug: penelope-health-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penelope-health/openapi/penelope-health-policies-api-openapi.yml
auth_types: []
description: Penelope uses API key authentication for secure access to the API. Each request must include your API key in the `x-api-key` header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Penelope Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: Penelope Health declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Penelope Health
provider_slug: penelope-health
scheme_count: 1
schemes:
- evidence: Penelope uses API key authentication for secure access to the API. Each request must include your API key in the `x-api-key` header.
  header: x-api-key
  how_to_obtain: Create a key on the API keys page (https://app.penelope.health/api-keys) of the Penelope app.
  location: header
  name: API Key
  type: apiKey
slug: penelope-health-authentication
source_filename: penelope-health-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.penelope.health/api-reference/authorization.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.penelope.health/api-reference/authorization.md\nsources:\n- https://docs.penelope.health/api-reference/authorization.md\n- https://docs.penelope.health/documentation/getting_started.md\ndescription: Penelope uses API key authentication for secure access to the API. Each request must include your API key in the `x-api-key` header.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Penelope uses API key authentication for secure access to the API. Each request must include your API key in the `x-api-key` header.\n  location: header\n  header: x-api-key\n  how_to_obtain: Create a key on the API keys page (https://app.penelope.health/api-keys) of the Penelope app.\ndocs: https://docs.penelope.health/api-reference/authorization.md\n"
source_yaml_url: https://artifacts.apis.io/penelope-health/authentication/penelope-health-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Healthcare
- Health Insurance
- Payer Policies
- Prior Authorization
- Medical Coverage
- Revenue Cycle Management
- MCP
---
