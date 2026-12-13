---
anonymous_access: false
api_key_in: []
api_specs:
- filename: screvi-com-openapi-generated.yml
  format: yaml
  label: Screvi API
  slug: screvi-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screvi-com/openapi/_ae-authored/screvi-com-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Screvi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Screvi declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Screvi
provider_slug: screvi-com
scheme_count: 2
schemes:
- evidence: 'Send a scoped API key as X-API-Key: sk_live_… or Authorization: Bearer sk_live_…. Create one under Settings → API in Screvi.'
  header: X-API-Key
  how_to_obtain: Create one under Settings → API in Screvi.
  location: header
  name: ApiKeyAuth
  type: apiKey
- evidence: 'Send a scoped API key as X-API-Key: sk_live_… or Authorization: Bearer sk_live_…. Create one under Settings → API in Screvi.'
  header: Authorization
  how_to_obtain: Create one under Settings → API in Screvi.
  location: header
  name: BearerAuth
  type: http-bearer
slug: screvi-com-authentication
source_filename: screvi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://api.screvi.com/api/docs#description/introduction
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.screvi.com/api/docs#description/introduction\nsources:\n- https://api.screvi.com/api/docs#description/introduction\n- https://screvi.com/docs/getting-started/what-is-screvi\n- https://screvi.com/docs/getting-started/quick-start\n- https://screvi.com/blog/how-to-keep-a-reading-journal\ndescription: Authentication\nschemes:\n- type: apiKey\n  name: ApiKeyAuth\n  evidence: 'Send a scoped API key as X-API-Key: sk_live_… or Authorization: Bearer sk_live_…. Create one under Settings → API in Screvi.'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create one under Settings → API in Screvi.\n- type: http-bearer\n  name: BearerAuth\n  evidence: 'Send a scoped API key as X-API-Key: sk_live_… or Authorization: Bearer sk_live_…. Create one under Settings → API in Screvi.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create one under Settings → API in\
  \ Screvi.\ndocs: https://api.screvi.com/api/docs#description/introduction\n"
source_yaml_url: https://artifacts.apis.io/screvi-com/authentication/screvi-com-authentication.yml
summary_line: 2 schemes
tags:
- Highlights
- Read-it-Later
- Productivity
- Artificial Intelligence
- Cross-Device
---
