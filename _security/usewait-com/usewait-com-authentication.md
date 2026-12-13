---
anonymous_access: false
api_key_in: []
api_specs:
- filename: usewait-com-openapi-generated.yml
  format: yaml
  label: UseWait API
  slug: usewait-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewait-com/openapi/_ae-authored/usewait-com-openapi-generated.yml
auth_types: []
description: Authentication schemes for UseWait API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: UseWait Authentication
name_suffix: Authentication
oauth_flows: []
overview: UseWait declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: UseWait
provider_slug: usewait-com
scheme_count: 2
schemes:
- evidence: 'Send it on every request, either as a bearer token or an x-api-key header:'
  header: Authorization
  how_to_obtain: Create and copy the key in the Dashboard at Settings → API Keys; the key looks like uw_live_…
  location: header
  name: Authorization
  type: http-bearer
- evidence: 'Send it on every request, either as a bearer token or an x-api-key header:'
  header: x-api-key
  how_to_obtain: Create and copy the key in the Dashboard at Settings → API Keys; the key looks like uw_live_…
  location: header
  name: x-api-key
  type: apiKey
slug: usewait-com-authentication
source_filename: usewait-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.usewait.com/authentication/
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.usewait.com/authentication/\nsources:\n- https://docs.usewait.com/authentication/\n- https://docs.usewait.com/quickstart/\ndescription: Authentication schemes for UseWait API\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'Send it on every request, either as a bearer token or an x-api-key header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create and copy the key in the Dashboard at Settings → API Keys; the key looks like uw_live_…\n- type: apiKey\n  name: x-api-key\n  evidence: 'Send it on every request, either as a bearer token or an x-api-key header:'\n  location: header\n  header: x-api-key\n  how_to_obtain: Create and copy the key in the Dashboard at Settings → API Keys; the key looks like uw_live_…\ndocs: https://docs.usewait.com/authentication/\n"
source_yaml_url: https://artifacts.apis.io/usewait-com/authentication/usewait-com-authentication.yml
summary_line: 2 schemes
tags:
- Waitlist Software
- AI Page Builder
- Cloudflare
- Developer Tools
---
