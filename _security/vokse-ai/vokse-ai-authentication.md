---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vokse-ai-api-openapi.json
  format: json
  label: vokse API API
  slug: vokse-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vokse-ai/openapi/_original/vokse-ai-api-openapi.json
auth_types: []
description: Authentication schemes for Vokse API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vokse Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vokse declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vokse
provider_slug: vokse-ai
scheme_count: 1
schemes:
- evidence: The vokse API authenticates every request with a Bearer API key.
  header: Authorization
  how_to_obtain: Create an API key in Settings → API keys in the vokse app; the secret is shown only once at creation time.
  location: header
  name: Bearer
  type: http-bearer
slug: vokse-ai-authentication
source_filename: vokse-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://www.vokse.ai/docs/api/guides/authentication
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.vokse.ai/docs/api/guides/authentication\nsources:\n- https://www.vokse.ai/docs/api/guides/authentication\n- https://www.vokse.ai/docs/api\n- https://www.vokse.ai/help/guides/getting-started\ndescription: Authentication schemes for Vokse API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: The vokse API authenticates every request with a Bearer API key.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Settings → API keys in the vokse app; the secret is shown only once at creation time.\ndocs: https://www.vokse.ai/docs/api/guides/authentication\n"
source_yaml_url: https://artifacts.apis.io/vokse-ai/authentication/vokse-ai-authentication.yml
summary_line: 1 scheme
tags:
- Budgeting
- Personal Finance
- AI Assistant
- Open Banking
- Envelope Budgeting
- Household Finance
- Mobile App
- Developer API
---
