---
anonymous_access: false
api_key_in: []
api_specs:
- filename: repolog-io-api-reference-openapi-generated.yml
  format: yaml
  label: Repolog api reference API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repolog-io/openapi/_ae-authored/repolog-io-api-reference-openapi-generated.yml
- filename: repolog-io-v1-openapi-generated.yml
  format: yaml
  label: Repolog v1 API
  slug: v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repolog-io/openapi/_ae-authored/repolog-io-v1-openapi-generated.yml
auth_types: []
description: Authentication for Repolog API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Repolog Authentication
name_suffix: Authentication
oauth_flows: []
overview: Repolog declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Repolog
provider_slug: repolog-io
scheme_count: 1
schemes:
- evidence: 'Send the key as a Bearer token: curl https://repolog.io/api/v1/websites \ -H "Authorization: Bearer rl_your_key_here"'
  header: Authorization
  how_to_obtain: Create a key in Settings → API keys, copy the prefixed rl_ key shown once.
  location: header
  name: Bearer
  type: http-bearer
slug: repolog-io-authentication
source_filename: repolog-io-authentication.yml
source_heading: Authentication Profile
source_url: https://repolog.io/docs/account/api-keys
source_yaml: "generated: '2026-12-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://repolog.io/docs/account/api-keys\nsources:\n- https://repolog.io/docs/account/api-keys\n- https://repolog.io/docs/quickstart\ndescription: Authentication for Repolog API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send the key as a Bearer token: curl https://repolog.io/api/v1/websites \\ -H \"Authorization: Bearer rl_your_key_here\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in Settings → API keys, copy the prefixed rl_ key shown once.\ndocs: https://repolog.io/docs/account/api-keys\n"
source_yaml_url: https://artifacts.apis.io/repolog-io/authentication/repolog-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- SEO
- AI
- WebsiteAudit
- Analytics
---
