---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for Route Mobile / TruSense APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Route Mobile / TruSense Authentication
name_suffix: Authentication
oauth_flows: []
overview: Route Mobile / TruSense declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Route Mobile / TruSense
provider_slug: route-mobile-trusense
scheme_count: 2
schemes:
- evidence: 'All requests carry an Authorization header. The source collection mixes two forms:'
  header: Authorization
  how_to_obtain: Obtain a JWT access token by calling the Authentication API (POST https://apis.rmlconnect.net/auth/v1/login/) with username and password.
  location: header
  name: Bearer token
  type: http-bearer
- evidence: Use the Authentication API to authenticate a user and retrieve a JWT access token.
  how_to_obtain: 'POST JSON {"username": "XXXXXX", "password": "XXXXXX"} to the login URL to receive a JWTAUTH token.'
  location: body
  name: Login endpoint
  token_url: https://apis.rmlconnect.net/auth/v1/login/
  type: other
slug: route-mobile-trusense-authentication
source_filename: route-mobile-trusense-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.rmlconnect.net/route-mobile-project/docs/authentication-template-api.md
source_yaml: "generated: '2026-11-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.rmlconnect.net/route-mobile-project/docs/authentication-template-api.md\nsources:\n- https://developer.rmlconnect.net/route-mobile-project/docs/authentication-template-api.md\n- https://developer.rmlconnect.net/route-mobile-project/docs/authentication.md\n- https://developer.rmlconnect.net/route-mobile-project/docs/rcs-authentication-api.md\n- https://developer.rmlconnect.net/route-mobile-project/docs/viber-authentication-api.md\ndescription: Authentication for Route Mobile / TruSense APIs\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'All requests carry an Authorization header. The source collection mixes two forms:'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a JWT access token by calling the Authentication API (POST https://apis.rmlconnect.net/auth/v1/login/) with username and\n    password.\n- type: other\n  name:\
  \ Login endpoint\n  evidence: Use the Authentication API to authenticate a user and retrieve a JWT access token.\n  location: body\n  token_url: https://apis.rmlconnect.net/auth/v1/login/\n  how_to_obtain: 'POST JSON {\"username\": \"XXXXXX\", \"password\": \"XXXXXX\"} to the login URL to receive a JWTAUTH token.'\ndocs: https://developer.rmlconnect.net/route-mobile-project/docs/authentication-template-api.md\n"
source_yaml_url: https://artifacts.apis.io/route-mobile-trusense/authentication/route-mobile-trusense-authentication.yml
summary_line: 2 schemes
tags:
- CPaaS
- Messaging
- Voice
- Email
- Verification
- Company
---
