---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vantaj-co-openapi-generated.yml
  format: yaml
  label: Vantaj API
  slug: vantaj-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vantaj-co/openapi/_ae-authored/vantaj-co-openapi-generated.yml
auth_types: []
description: Authentication methods published on Vantaj documentation
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vantaj Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vantaj declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vantaj
provider_slug: vantaj-co
scheme_count: 1
schemes:
- evidence: 'Both the REST API and the MCP server authenticate with a standard bearer header: Authorization: Bearer vtj_live_your_key_here'
  header: Authorization
  how_to_obtain: Generate key under Settings → API Keys
  location: header
  name: API Key
  type: http-bearer
slug: vantaj-co-authentication
source_filename: vantaj-co-authentication.yml
source_heading: Authentication Profile
source_url: https://vantaj.co/docs/api-keys/
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vantaj.co/docs/api-keys/\nsources:\n- https://vantaj.co/docs/api-keys/\n- https://vantaj.co/docs/quick-start/\ndescription: Authentication methods published on Vantaj documentation\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Both the REST API and the MCP server authenticate with a standard bearer header: Authorization: Bearer vtj_live_your_key_here'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate key under Settings → API Keys\ndocs: https://vantaj.co/docs/api-keys/\n"
source_yaml_url: https://artifacts.apis.io/vantaj-co/authentication/vantaj-co-authentication.yml
summary_line: 1 scheme
tags:
- Monitoring
- Uptime
- Status Pages
- Alerts
---
