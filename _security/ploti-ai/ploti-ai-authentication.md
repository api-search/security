---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ploti-ai-v1-openapi.json
  format: json
  label: Ploti API V1 API
  slug: ploti-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ploti-ai/openapi/_original/ploti-ai-v1-openapi.json
auth_types: []
description: Authentication schemes for Ploti API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Ploti Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ploti declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Ploti
provider_slug: ploti-ai
scheme_count: 1
schemes:
- evidence: 'Everything you build on Ploti’s official real estate records signs in with an API key : a secret string that lets a program act as you in your workspace, your team’s Ploti account.'
  header: Authorization
  how_to_obtain: A workspace owner or admin makes keys in Ploti under Settings → API keys. A key starts with pmcp_ and is shown once.
  location: header
  name: API Key
  type: http-bearer
slug: ploti-ai-authentication
source_filename: ploti-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://www.ploti.ai/docs/developers/keys-and-setup
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.ploti.ai/docs/developers/keys-and-setup\nsources:\n- https://www.ploti.ai/docs/developers/keys-and-setup\n- https://www.ploti.ai/docs/getting-started/quickstart\n- https://www.ploti.ai/docs/getting-started/coverage-areas\n- https://www.ploti.ai/docs/getting-started/ordinance-coverage\ndescription: Authentication schemes for Ploti API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Everything you build on Ploti’s official real estate records signs in with an API key : a secret string that lets a program act as\n    you in your workspace, your team’s Ploti account.'\n  location: header\n  header: Authorization\n  how_to_obtain: A workspace owner or admin makes keys in Ploti under Settings → API keys. A key starts with pmcp_ and is shown once.\ndocs: https://www.ploti.ai/docs/developers/keys-and-setup\n"
source_yaml_url: https://artifacts.apis.io/ploti-ai/authentication/ploti-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Real Estate
- Artificial Intelligence
- Data
---
