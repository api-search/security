---
anonymous_access: false
api_key_in: []
api_specs:
- filename: autotouch-openapi-generated.yml
  format: yaml
  label: Autotouch AI API
  slug: autotouch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autotouch/openapi/_ae-authored/autotouch-openapi-generated.yml
auth_types: []
description: Authentication uses developer API keys passed in request headers.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Autotouch AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Autotouch AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Autotouch AI
provider_slug: autotouch
scheme_count: 1
schemes:
- evidence: 'Use either header format below: Authorization: Bearer stk_...'
  header: Authorization
  how_to_obtain: Sign up or sign in at app.autotouch.ai/signup, open Settings → Developer API and choose Create key. Copy the stk_… value when it is shown.
  location: header
  name: Authorization
  type: http-bearer
slug: autotouch-authentication
source_filename: autotouch-authentication.yml
source_heading: Authentication Profile
source_url: https://www.autotouch.ai/docs/api/authentication
source_yaml: "generated: '2026-12-05'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.autotouch.ai/docs/api/authentication\nsources:\n- https://www.autotouch.ai/docs/api/authentication\n- https://www.autotouch.ai/md/docs/api/authentication.md\n- https://www.autotouch.ai/docs/api/quickstart\n- https://www.autotouch.ai/md/docs/api/quickstart.md\ndescription: Authentication uses developer API keys passed in request headers.\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'Use either header format below: Authorization: Bearer stk_...'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign up or sign in at app.autotouch.ai/signup, open Settings → Developer API and choose Create key. Copy the stk_… value when\n    it is shown.\nnote: No OAuth2 flows are documented. 1 extracted row(s) were dropped because their quote was not on the page.\ndocs: https://www.autotouch.ai/docs/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/autotouch/authentication/autotouch-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Sales Engagement
- Automation
- Outbound
- B2B
---
