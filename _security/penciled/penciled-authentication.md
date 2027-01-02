---
anonymous_access: false
api_key_in: []
api_specs:
- filename: penciled-agents-api-openapi.yml
  format: yaml
  label: Penciled Agents API
  slug: penciled-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-agents-api-openapi.yml
- filename: penciled-call-api-openapi.yml
  format: yaml
  label: Penciled Call API
  slug: penciled-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-call-api-openapi.yml
- filename: penciled-calls-api-openapi.yml
  format: yaml
  label: Penciled Calls API
  slug: penciled-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-calls-api-openapi.yml
- filename: penciled-outcomes-api-openapi.yml
  format: yaml
  label: Penciled Outcomes API
  slug: penciled-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-outcomes-api-openapi.yml
- filename: penciled-patients-api-openapi.yml
  format: yaml
  label: Penciled Patients API
  slug: penciled-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-patients-api-openapi.yml
- filename: penciled-variables-api-openapi.yml
  format: yaml
  label: Penciled Variables API
  slug: penciled-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-variables-api-openapi.yml
- filename: penciled-waitlist-api-openapi.yml
  format: yaml
  label: Penciled Waitlist API
  slug: penciled-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-waitlist-api-openapi.yml
- filename: penciled-waitlist-runs-api-openapi.yml
  format: yaml
  label: Penciled Waitlist Runs API
  slug: penciled-waitlist-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-waitlist-runs-api-openapi.yml
- filename: penciled-waitlistruns-api-openapi.yml
  format: yaml
  label: Penciled Waitlistruns API
  slug: penciled-waitlistruns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-waitlistruns-api-openapi.yml
auth_types: []
description: All API endpoints are authenticated using your unique API key.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Penciled Authentication
name_suffix: Authentication
oauth_flows: []
overview: Penciled declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Penciled
provider_slug: penciled
scheme_count: 1
schemes:
- evidence: All API endpoints are authenticated using your unique API key.
  header: Authorization
  how_to_obtain: Visit https://app.penciled.com and make an account to get your API key.
  location: header
  name: Bearer token
  type: http-bearer
slug: penciled-authentication
source_filename: penciled-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.penciled.com/api-reference/introduction#authentication
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.penciled.com/api-reference/introduction#authentication\nsources:\n- https://docs.penciled.com/api-reference/introduction#authentication\n- https://docs.penciled.com/quickstart#get-an-api-key\n- https://docs.penciled.com/quickstart.md\n- https://docs.penciled.com/quickstart\ndescription: All API endpoints are authenticated using your unique API key.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: All API endpoints are authenticated using your unique API key.\n  location: header\n  header: Authorization\n  how_to_obtain: Visit https://app.penciled.com and make an account to get your API key.\ndocs: https://docs.penciled.com/api-reference/introduction#authentication\n"
source_yaml_url: https://artifacts.apis.io/penciled/authentication/penciled-authentication.yml
summary_line: 1 scheme
tags:
- Healthcare
- Physical Therapy
- AI Scheduling
- Voice AI
- Patient Communication
- WebPT Integration
- Webhook
---
