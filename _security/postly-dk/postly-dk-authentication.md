---
anonymous_access: false
api_key_in: []
api_specs:
- filename: postly-dk-api-openapi.json
  format: json
  label: Postly API API
  slug: postly-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postly-dk/openapi/_original/postly-dk-api-openapi.json
auth_types:
- http-bearer
description: Authentication uses an API key passed as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Postly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Postly secures its APIs with http-bearer across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Postly
provider_slug: postly-dk
scheme_count: 1
schemes:
- evidence: 'Authorization: Bearer pk_test_postly_xxxxxxxxxxxxxxxx'
  header: Authorization
  how_to_obtain: Open a free business account, and create a test key under API in your account (the key starts with pk_test_postly_ or pk_postly_ for live).
  location: header
  name: Bearer
  type: http-bearer
slug: postly-dk-authentication
source_filename: postly-dk-authentication.yml
source_heading: Authentication Profile
source_url: https://postly.dk/en/api/getting-started
source_yaml: "generated: '2026-12-31'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://postly.dk/en/api/getting-started\nsources:\n- https://postly.dk/en/api/getting-started\ndescription: Authentication uses an API key passed as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Authorization: Bearer pk_test_postly_xxxxxxxxxxxxxxxx'\n  location: header\n  header: Authorization\n  how_to_obtain: Open a free business account, and create a test key under API in your account (the key starts with pk_test_postly_ or pk_postly_\n    for live).\ndocs: https://postly.dk/en/api/getting-started\n"
source_yaml_url: https://artifacts.apis.io/postly-dk/authentication/postly-dk-authentication.yml
summary_line: http-bearer · 1 scheme
tags:
- Company
- Mailing
- API
- Denmark
- Automation
- Digital
---
