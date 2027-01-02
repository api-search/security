---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pricemoov Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pricemoov declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pricemoov
provider_slug: pricemoov
scheme_count: 1
schemes:
- evidence: The Pricemoov API uses API keys to authenticate requests.
  header: Authorization
  how_to_obtain: POST to https://api.pricemoov.com/login/ with JSON body containing "email" and "password" returns a JWT token.
  location: header
  name: Authorization
  token_url: https://api.pricemoov.com/login/
  type: http-bearer
slug: pricemoov-authentication
source_filename: pricemoov-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.pricemoov.com/authentication.md
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.pricemoov.com/authentication.md\nsources:\n- https://docs.pricemoov.com/authentication.md\n- https://docs.pricemoov.com/getting-started.md\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: The Pricemoov API uses API keys to authenticate requests.\n  location: header\n  header: Authorization\n  token_url: https://api.pricemoov.com/login/\n  how_to_obtain: POST to https://api.pricemoov.com/login/ with JSON body containing \"email\" and \"password\" returns a JWT token.\ndocs: https://docs.pricemoov.com/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/pricemoov/authentication/pricemoov-authentication.yml
summary_line: 1 scheme
tags:
- Pricing software
- Retail
- Distribution
- B2B pricing
- Price Intelligence
- AI Agents
- ERP Integration
---
