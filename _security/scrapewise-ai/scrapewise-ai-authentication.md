---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scrapewise-ai-openapi-generated.yml
  format: yaml
  label: Scrapewise API
  slug: scrapewise-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapewise-ai/openapi/_ae-authored/scrapewise-ai-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Scrapewise Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scrapewise declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Scrapewise
provider_slug: scrapewise-ai
scheme_count: 1
schemes:
- evidence: 'Send the key in the Authorization header, never in the address: Authorization: Bearer sw_live_<prefix>.<secret> .'
  header: Authorization
  how_to_obtain: Generate a Read or Full API key in the portal (portal.scrapewise.ai/settings/api-keys).
  location: header
  name: Bearer
  type: http-bearer
slug: scrapewise-ai-authentication
source_filename: scrapewise-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.scrapewise.ai/account/api-keys
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.scrapewise.ai/account/api-keys\nsources:\n- https://docs.scrapewise.ai/account/api-keys\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send the key in the Authorization header, never in the address: Authorization: Bearer sw_live_<prefix>.<secret> .'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a Read or Full API key in the portal (portal.scrapewise.ai/settings/api-keys).\ndocs: https://docs.scrapewise.ai/account/api-keys\n"
source_yaml_url: https://artifacts.apis.io/scrapewise-ai/authentication/scrapewise-ai-authentication.yml
summary_line: 1 scheme
tags:
- Web Data
- API Platform
- Web Scraping
- AI Tools
- Competitive Intelligence
- Company
---
