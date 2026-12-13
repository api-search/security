---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scholar-sidekick-com-checks-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Checks API
  slug: scholar-sidekick-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-checks-api-openapi.yml
- filename: scholar-sidekick-com-export-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Export API
  slug: scholar-sidekick-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-export-api-openapi.yml
- filename: scholar-sidekick-com-format-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Format API
  slug: scholar-sidekick-com-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-format-api-openapi.yml
- filename: scholar-sidekick-com-health-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Health API
  slug: scholar-sidekick-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-health-api-openapi.yml
- filename: scholar-sidekick-com-resolve-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Resolve API
  slug: scholar-sidekick-com-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-resolve-api-openapi.yml
- filename: scholar-sidekick-com-styles-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Styles API
  slug: scholar-sidekick-com-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-styles-api-openapi.yml
- filename: scholar-sidekick-com-verify-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Verify API
  slug: scholar-sidekick-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-verify-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Scholar Sidekick Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scholar Sidekick declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Scholar Sidekick
provider_slug: scholar-sidekick-com
scheme_count: 1
schemes:
- evidence: 'Everything runs anonymously by default on a rate-limited free tier - the hosted endpoints ( POST /api/mcp and the ChatGPT-app /api/apps/mcp ) and the stdio server all work with no credential. To raise your limits, create a free first-party key at /account and send SCHOLAR_API_KEY (as Authorization: Bearer ssk_… against scholar-sidekick.com) - or use a RapidAPI key for paid/managed tiers.'
  header: Authorization
  how_to_obtain: Create a free first‑party API key at https://scholar-sidekick.com/account (prefixed ssk_) or use a RapidAPI key.
  location: header
  name: Bearer token
  type: http-bearer
slug: scholar-sidekick-com-authentication
source_filename: scholar-sidekick-com-authentication.yml
source_heading: Authentication Profile
source_url: https://scholar-sidekick.com/docs#pricing
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://scholar-sidekick.com/docs#pricing\nsources:\n- https://scholar-sidekick.com/docs#pricing\n- https://scholar-sidekick.com/api/apps/mcp\n- https://scholar-sidekick.com/mcp.md\n- https://scholar-sidekick.com/mcp#prompt-kit\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Everything runs anonymously by default on a rate-limited free tier - the hosted endpoints ( POST /api/mcp and the ChatGPT-app /api/apps/mcp\n    ) and the stdio server all work with no credential. To raise your limits, create a free first-party key at /account and send SCHOLAR_API_KEY\n    (as Authorization: Bearer ssk_… against scholar-sidekick.com) - or use a RapidAPI key for paid/managed tiers.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a free first‑party API key at https://scholar-sidekick.com/account (prefixed ssk_) or use a RapidAPI\
  \ key.\nnote: No OAuth flows are used.\ndocs: https://scholar-sidekick.com/docs#pricing\n"
source_yaml_url: https://artifacts.apis.io/scholar-sidekick-com/authentication/scholar-sidekick-com-authentication.yml
summary_line: 1 scheme
tags:
- Citations
- Academic
- Tools
- Free
- Open Source
---
