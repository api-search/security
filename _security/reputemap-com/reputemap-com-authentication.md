---
anonymous_access: false
api_key_in: []
api_specs:
- filename: reputemap-com-openapi-generated.yml
  format: yaml
  label: ReputeMap API
  slug: reputemap-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reputemap-com/openapi/_ae-authored/reputemap-com-openapi-generated.yml
auth_types: []
description: Authentication uses an API key passed as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ReputeMap Authentication
name_suffix: Authentication
oauth_flows: []
overview: ReputeMap declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ReputeMap
provider_slug: reputemap-com
scheme_count: 1
schemes:
- evidence: 'For every other client: an API key from Settings → API keys (looks like rmk_… , shown once).'
  header: Authorization
  how_to_obtain: Generate an API key in ReputeMap Settings → API keys.
  location: header
  name: API Key
  type: apiKey
slug: reputemap-com-authentication
source_filename: reputemap-com-authentication.yml
source_heading: Authentication Profile
source_url: https://reputemap.com/docs/mcp
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://reputemap.com/docs/mcp\nsources:\n- https://reputemap.com/docs/mcp\n- https://reputemap.com/docs/getting-started\ndescription: Authentication uses an API key passed as a Bearer token in the Authorization header.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'For every other client: an API key from Settings → API keys (looks like rmk_… , shown once).'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key in ReputeMap Settings → API keys.\ndocs: https://reputemap.com/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/reputemap-com/authentication/reputemap-com-authentication.yml
summary_line: 1 scheme
tags:
- Review Management
- Google Reviews
- Software-as-a-Service
- Multi-Location
- Agency
---
