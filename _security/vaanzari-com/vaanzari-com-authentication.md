---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vaanzari-com-stablecoin-api-openapi.yml
  format: yaml
  label: vaanzari-com Stablecoin API
  slug: vaanzari-com-stablecoin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaanzari-com/openapi/vaanzari-com-stablecoin-api-openapi.yml
auth_types: []
description: Authentication methods published for Vaanzari
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: vaanzari-com Authentication
name_suffix: Authentication
oauth_flows: []
overview: vaanzari-com declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: vaanzari-com
provider_slug: vaanzari-com
scheme_count: 2
schemes:
- authorize_url: https://vaanzari.com/oauth/authorize
  evidence: '"authorization_endpoint": "https://vaanzari.com/oauth/authorize"'
  how_to_obtain: client registers with the authorization server; token endpoint auth method is "none" meaning no client secret is required
  name: OAuth2
  scopes:
  - account.read
  - profile.write
  - cart.read
  - cart.write
  - picks.read
  - picks.write
  - orders.read
  - orders.write
  - rewards.read
  - support.read
  - support.write
  token_url: https://vaanzari.com/oauth/token
  type: oauth2
- evidence: '"bearer_methods_supported": [ "header" ]'
  header: Authorization
  location: header
  name: Bearer Token
  type: http-bearer
slug: vaanzari-com-authentication
source_filename: vaanzari-com-authentication.yml
source_heading: Authentication Profile
source_url: https://vaanzari.com/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vaanzari.com/.well-known/oauth-authorization-server\nsources:\n- https://vaanzari.com/.well-known/oauth-authorization-server\n- https://vaanzari.com/.well-known/oauth-protected-resource/mcp\ndescription: Authentication methods published for Vaanzari\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: '\"authorization_endpoint\": \"https://vaanzari.com/oauth/authorize\"'\n  token_url: https://vaanzari.com/oauth/token\n  authorize_url: https://vaanzari.com/oauth/authorize\n  scopes:\n  - account.read\n  - profile.write\n  - cart.read\n  - cart.write\n  - picks.read\n  - picks.write\n  - orders.read\n  - orders.write\n  - rewards.read\n  - support.read\n  - support.write\n  how_to_obtain: client registers with the authorization server; token endpoint auth method is \"none\" meaning no client secret is required\n- type: http-bearer\n  name: Bearer Token\n  evidence: '\"bearer_methods_supported\"\
  : [ \"header\" ]'\n  location: header\n  header: Authorization\ndocs: https://vaanzari.com/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/vaanzari-com/authentication/vaanzari-com-authentication.yml
summary_line: 2 schemes
tags:
- Sarees
- Catalog API
- Artisans
---
