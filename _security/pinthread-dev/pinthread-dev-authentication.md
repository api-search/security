---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pinthread-dev-openapi-generated.yml
  format: yaml
  label: Pinthread API
  slug: pinthread-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinthread-dev/openapi/_ae-authored/pinthread-dev-openapi-generated.yml
auth_types: []
description: Authentication uses an agent token sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pinthread Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pinthread declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pinthread
provider_slug: pinthread-dev
scheme_count: 1
schemes:
- evidence: 'Send one on every request: Authorization: Bearer ptk_YOUR_TOKEN'
  header: Authorization
  how_to_obtain: Create an agent token in your project's Agent access tab. Tokens start with ptk_ and are shown once.
  location: header
  name: Bearer
  type: http-bearer
slug: pinthread-dev-authentication
source_filename: pinthread-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://pinthread.dev/docs/api/
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pinthread.dev/docs/api/\nsources:\n- https://pinthread.dev/docs/api/\ndescription: Authentication uses an agent token sent as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send one on every request: Authorization: Bearer ptk_YOUR_TOKEN'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an agent token in your project's Agent access tab. Tokens start with ptk_ and are shown once.\ndocs: https://pinthread.dev/docs/api/\n"
source_yaml_url: https://artifacts.apis.io/pinthread-dev/authentication/pinthread-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Feedback
- Web
- Development
---
