---
anonymous_access: false
api_key_in: []
api_specs:
- filename: taufunctions-com-openapi-generated.yml
  format: yaml
  label: TauFunctions API
  slug: taufunctions-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taufunctions-com/openapi/_ae-authored/taufunctions-com-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TauFunctions Authentication
name_suffix: Authentication
oauth_flows: []
overview: TauFunctions declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TauFunctions
provider_slug: taufunctions-com
scheme_count: 1
schemes:
- evidence: 'All requests need: Authorization: Bearer $TF_API_KEY'
  header: Authorization
  how_to_obtain: Sign up for a free API key via the signup endpoint (POST https://taufunctions.com/api/signup) or through the Get Started page; the key is shown once and can be created in the dashboard.
  location: header
  name: Bearer
  type: http-bearer
slug: taufunctions-com-authentication
source_filename: taufunctions-com-authentication.yml
source_heading: Authentication Profile
source_url: https://taufunctions.com/get-started?plan=solo
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://taufunctions.com/get-started?plan=solo\nsources:\n- https://taufunctions.com/get-started?plan=solo\n- https://taufunctions.com/get-started?plan=pro\n- https://taufunctions.com/docs/quickstart.html\n- https://taufunctions.com/docs/quickstart/claude-code.html\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'All requests need: Authorization: Bearer $TF_API_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign up for a free API key via the signup endpoint (POST https://taufunctions.com/api/signup) or through the Get Started page;\n    the key is shown once and can be created in the dashboard.\ndocs: https://taufunctions.com/get-started?plan=solo\n"
source_yaml_url: https://artifacts.apis.io/taufunctions-com/authentication/taufunctions-com-authentication.yml
summary_line: 1 scheme
tags:
- Serverless
- Functions
- Cloud
- Platform
---
