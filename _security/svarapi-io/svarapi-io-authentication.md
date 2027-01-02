---
anonymous_access: false
api_key_in: []
api_specs:
- filename: svarapi-io-openapi-generated.yml
  format: yaml
  label: Svara API
  slug: svarapi-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svarapi-io/openapi/_ae-authored/svarapi-io-openapi-generated.yml
auth_types:
- http-bearer
description: Authentication schemes for Svara API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Svara Authentication
name_suffix: Authentication
oauth_flows: []
overview: Svara secures its APIs with http-bearer across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Svara
provider_slug: svarapi-io
scheme_count: 1
schemes:
- evidence: 'All API requests must include your API key in the Authorization header as a Bearer token:'
  header: Authorization
  how_to_obtain: Get your API key from the Svara dashboard (see Quickstart page).
  location: header
  name: Bearer token
  type: http-bearer
slug: svarapi-io-authentication
source_filename: svarapi-io-authentication.yml
source_heading: Authentication Profile
source_url: https://svarapi.io/docs/authentication
source_yaml: "generated: '2026-12-31'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://svarapi.io/docs/authentication\nsources:\n- https://svarapi.io/docs/authentication\n- https://svarapi.io/docs/quickstart\ndescription: Authentication schemes for Svara API\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'All API requests must include your API key in the Authorization header as a Bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Get your API key from the Svara dashboard (see Quickstart page).\ndocs: https://svarapi.io/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/svarapi-io/authentication/svarapi-io-authentication.yml
summary_line: http-bearer · 1 scheme
tags:
- LinkedIn
- Voice notes
- API
- Chrome extension
- Messaging
---
