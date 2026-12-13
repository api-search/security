---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication uses OAuth bearer tokens.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ship.com Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ship.com declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Ship.com
provider_slug: ship-com
scheme_count: 2
schemes:
- evidence: Authentication uses OAuth bearer tokens.
  flows:
  - client_credentials
  how_to_obtain: Send your account email and password as HTTP request headers named email and password to the token endpoint.
  name: OAuth2 Bearer Token
  token_url: https://app.ship.com/public/token
  type: oauth2
- evidence: 'Include the token on every request as Authorization: Bearer <token>.'
  header: Authorization
  location: header
  name: Bearer Token
  type: http-bearer
slug: ship-com-authentication
source_filename: ship-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.ship.com/api/authentication
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.ship.com/api/authentication\nsources:\n- https://www.ship.com/api/authentication\n- https://www.ship.com/api/token-generation\n- https://www.ship.com/api/token-refresh\n- https://help.ship.com/knowledge/shopify-setup-\ndescription: Authentication uses OAuth bearer tokens.\nschemes:\n- type: oauth2\n  name: OAuth2 Bearer Token\n  evidence: Authentication uses OAuth bearer tokens.\n  flows:\n  - client_credentials\n  token_url: https://app.ship.com/public/token\n  how_to_obtain: Send your account email and password as HTTP request headers named email and password to the token endpoint.\n- type: http-bearer\n  name: Bearer Token\n  evidence: 'Include the token on every request as Authorization: Bearer <token>.'\n  location: header\n  header: Authorization\ndocs: https://www.ship.com/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/ship-com/authentication/ship-com-authentication.yml
summary_line: 2 schemes
tags:
- Shipping
- Artificial Intelligence
- E-Commerce
- Logistics
- Software-as-a-Service
---
