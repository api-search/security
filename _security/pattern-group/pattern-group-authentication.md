---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pattern-group-openapi-generated.yml
  format: yaml
  label: Pattern API
  slug: pattern-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pattern-group/openapi/_ae-authored/pattern-group-openapi-generated.yml
auth_types: []
description: Authentication schemes for Pattern Hub API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pattern Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pattern declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Pattern
provider_slug: pattern-group
scheme_count: 2
schemes:
- evidence: 'All API endpoints require a Bearer token in the Authorization header: Authorization: Bearer <your_token>'
  header: Authorization
  how_to_obtain: API keys are managed in your organization settings at hub.pattern.com . Navigate to Settings → API Credentials to generate or manage keys.
  location: header
  name: Bearer
  type: http-bearer
- evidence: Exchange client credentials for an access token using OAuth2 client credentials grant flow.
  flows:
  - client_credentials
  how_to_obtain: Exchange client credentials for an access token using OAuth2 client credentials grant flow.
  name: OAuth2 Client Credentials
  token_url: https://api.pattern.com/hub/login
  type: oauth2
slug: pattern-group-authentication
source_filename: pattern-group-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.pattern.com/authentication
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.pattern.com/authentication\nsources:\n- https://developer.pattern.com/authentication\n- https://developer.pattern.com/operation/operation-post-login\ndescription: Authentication schemes for Pattern Hub API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'All API endpoints require a Bearer token in the Authorization header: Authorization: Bearer <your_token>'\n  location: header\n  header: Authorization\n  how_to_obtain: API keys are managed in your organization settings at hub.pattern.com . Navigate to Settings → API Credentials to generate or\n    manage keys.\n- type: oauth2\n  name: OAuth2 Client Credentials\n  evidence: Exchange client credentials for an access token using OAuth2 client credentials grant flow.\n  flows:\n  - client_credentials\n  token_url: https://api.pattern.com/hub/login\n  how_to_obtain: Exchange client credentials for an access\
  \ token using OAuth2 client credentials grant flow.\ndocs: https://developer.pattern.com/authentication\n"
source_yaml_url: https://artifacts.apis.io/pattern-group/authentication/pattern-group-authentication.yml
summary_line: 2 schemes
tags:
- E-Commerce
- Platform
- Acceleration
- Marketplace
- Social Commerce
- Company
---
