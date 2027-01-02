---
anonymous_access: false
api_key_in: []
api_specs:
- filename: finic-ask-api-openapi.yml
  format: yaml
  label: Finic Ask API
  slug: finic-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-ask-api-openapi.yml
- filename: finic-business-records-api-openapi.yml
  format: yaml
  label: Finic Business records API
  slug: finic-business-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-business-records-api-openapi.yml
- filename: finic-businesses-api-openapi.yml
  format: yaml
  label: Finic Businesses API
  slug: finic-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-businesses-api-openapi.yml
- filename: finic-calibrate-api-openapi.yml
  format: yaml
  label: Finic Calibrate API
  slug: finic-calibrate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-calibrate-api-openapi.yml
- filename: finic-events-api-openapi.yml
  format: yaml
  label: Finic Events API
  slug: finic-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-events-api-openapi.yml
- filename: finic-identify-api-openapi.yml
  format: yaml
  label: Finic Identify API
  slug: finic-identify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-identify-api-openapi.yml
- filename: finic-jobs-api-openapi.yml
  format: yaml
  label: Finic Jobs API
  slug: finic-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-jobs-api-openapi.yml
- filename: finic-score-api-openapi.yml
  format: yaml
  label: Finic Score API
  slug: finic-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-score-api-openapi.yml
- filename: finic-screenings-api-openapi.yml
  format: yaml
  label: Finic Screenings API
  slug: finic-screenings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-screenings-api-openapi.yml
- filename: finic-verifications-api-openapi.yml
  format: yaml
  label: Finic Verifications API
  slug: finic-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-verifications-api-openapi.yml
- filename: finic-webhooks-api-openapi.yml
  format: yaml
  label: Finic Webhooks API
  slug: finic-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-webhooks-api-openapi.yml
auth_types: []
description: Authentication schemes for Finic API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Finic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Finic declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Finic
provider_slug: finic
scheme_count: 2
schemes:
- evidence: 'Send an API key as a bearer token on every API request:'
  header: Authorization
  how_to_obtain: Create keys in the Finic app under API keys; a key starts with `gsk_` and is shown once.
  location: header
  name: API key
  type: http-bearer
- evidence: '`/mcp` follows MCP''s authorization spec (OAuth 2.1):'
  header: Authorization
  how_to_obtain: Sign in via the sign‑in link shown by the AI client; the client receives an access token automatically after approval.
  location: header
  name: MCP sign‑in
  scopes:
  - decide
  type: oauth2
slug: finic-authentication
source_filename: finic-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.finic.ai/authentication.md
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.finic.ai/authentication.md\nsources:\n- https://docs.finic.ai/authentication.md\n- https://docs.finic.ai/score-api/endpoints/ai-token-fraud.md\n- https://docs.finic.ai/quickstart.md\n- https://docs.finic.ai/agent-quickstart.md\ndescription: Authentication schemes for Finic API\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: 'Send an API key as a bearer token on every API request:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create keys in the Finic app under API keys; a key starts with `gsk_` and is shown once.\n- type: oauth2\n  name: MCP sign‑in\n  evidence: '`/mcp` follows MCP''s authorization spec (OAuth 2.1):'\n  location: header\n  header: Authorization\n  scopes:\n  - decide\n  how_to_obtain: Sign in via the sign‑in link shown by the AI client; the client receives an access token automatically after approval.\ndocs: https://docs.finic.ai/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/finic/authentication/finic-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Fraud Prevention
- Real-Time
- Decisioning
---
