---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aiheadshot-me-health-api-openapi.yml
  format: yaml
  label: aiheadshot.me Health API
  slug: aiheadshot-me-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiheadshot-me/openapi/aiheadshot-me-health-api-openapi.yml
- filename: aiheadshot-me-me-api-openapi.yml
  format: yaml
  label: aiheadshot.me Me API
  slug: aiheadshot-me-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiheadshot-me/openapi/aiheadshot-me-me-api-openapi.yml
auth_types: []
description: Authentication schemes for aiheadshot.me
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: aiheadshot.me Authentication
name_suffix: Authentication
oauth_flows: []
overview: aiheadshot.me declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: aiheadshot.me
provider_slug: aiheadshot-me
scheme_count: 2
schemes:
- evidence: 'Authorization: Bearer sk-your-key'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
- evidence: 'The `x-api-key: sk-your-key` header is also accepted.'
  header: x-api-key
  location: header
  name: x-api-key
  type: apiKey
slug: aiheadshot-me-authentication
source_filename: aiheadshot-me-authentication.yml
source_heading: Authentication Profile
source_url: https://aiheadshot.me/auth.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://aiheadshot.me/auth.md\nsources:\n- https://aiheadshot.me/auth.md\ndescription: Authentication schemes for aiheadshot.me\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Authorization: Bearer sk-your-key'\n  location: header\n  header: Authorization\n- type: apiKey\n  name: x-api-key\n  evidence: 'The `x-api-key: sk-your-key` header is also accepted.'\n  location: header\n  header: x-api-key\ndocs: https://aiheadshot.me/auth.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/aiheadshot-me/authentication/aiheadshot-me-authentication.yml
summary_line: 2 schemes
tags:
- AI headshots
- Professional photography
---
