---
anonymous_access: false
api_key_in: []
api_specs:
- filename: selfielabstudio-com-openapi-generated.yml
  format: yaml
  label: Selfie Lab API
  slug: selfielabstudio-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selfielabstudio-com/openapi/_ae-authored/selfielabstudio-com-openapi-generated.yml
auth_types: []
description: Authentication methods for Selfie Lab
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Selfie Lab Authentication
name_suffix: Authentication
oauth_flows: []
overview: Selfie Lab declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Selfie Lab
provider_slug: selfielabstudio-com
scheme_count: 3
schemes:
- evidence: 'Auth: OAuth 2.1 (authorization code + PKCE) via browser window'
  flows:
  - authorization_code
  how_to_obtain: User signs in via a browser window and authorizes the application; the connector receives an access token.
  name: OAuth 2.1
  type: oauth2
- evidence: 'X-API-Key: sl_your_api_key'
  header: X-API-Key
  how_to_obtain: Generate a personal API key (prefixed with sl_) from the Selfie Lab CLI or dashboard and set it in the request header.
  location: header
  name: X-API-Key
  type: apiKey
- evidence: 'Authorization: Bearer sl_your_api_key'
  header: Authorization
  how_to_obtain: Generate a personal API key (prefixed with sl_) from the Selfie Lab CLI or dashboard and include it as a Bearer token in the Authorization header.
  location: header
  name: Bearer Token
  type: apiKey
slug: selfielabstudio-com-authentication
source_filename: selfielabstudio-com-authentication.yml
source_heading: Authentication Profile
source_url: https://selfielabstudio.com/developers/mcp
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://selfielabstudio.com/developers/mcp\nsources:\n- https://selfielabstudio.com/developers/mcp\n- https://selfielabstudio.com/tutorials/getting-started-with-the-canvas\n- https://selfielabstudio.com/selfielab/store/styles/cozy-stream-setup-8yy252\n- https://selfielabstudio.com/selfielab/store/styles/pod-camera-rig-setup-x1746i\ndescription: Authentication methods for Selfie Lab\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: 'Auth: OAuth 2.1 (authorization code + PKCE) via browser window'\n  flows:\n  - authorization_code\n  how_to_obtain: User signs in via a browser window and authorizes the application; the connector receives an access token.\n- type: apiKey\n  name: X-API-Key\n  evidence: 'X-API-Key: sl_your_api_key'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Generate a personal API key (prefixed with sl_) from the Selfie Lab CLI or dashboard and\
  \ set it in the request header.\n- type: apiKey\n  name: Bearer Token\n  evidence: 'Authorization: Bearer sl_your_api_key'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a personal API key (prefixed with sl_) from the Selfie Lab CLI or dashboard and include it as a Bearer token in the\n    Authorization header.\ndocs: https://selfielabstudio.com/developers/mcp\n"
source_yaml_url: https://artifacts.apis.io/selfielabstudio-com/authentication/selfielabstudio-com-authentication.yml
summary_line: 3 schemes
tags:
- Artificial Intelligence
- Image Generation
- Video Generation
- Creative Tools
- Platform
---
