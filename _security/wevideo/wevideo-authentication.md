---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wevideo-openapi-generated.yml
  format: yaml
  label: WeVideo Public API
  slug: wevideo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wevideo/openapi/_ae-authored/wevideo-openapi-generated.yml
auth_types: []
description: Authentication methods for WeVideo API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: WeVideo Authentication
name_suffix: Authentication
oauth_flows: []
overview: WeVideo declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: WeVideo
provider_slug: wevideo
scheme_count: 3
schemes:
- evidence: 'The returned token should be sent as an Authorization: Bearer <token> header.'
  header: Authorization
  how_to_obtain: Generate an API token via POST /public/api-tokens/:userId
  location: header
  name: Bearer
  type: http-bearer
- evidence: 'Include your API secret in the Authorization header: Authorization: WEVSIMPLE <YOUR_API_SECRET>'
  header: Authorization
  how_to_obtain: API secret is provided by the WeVideo API solutions team when you register as a partner.
  location: header
  name: WEVSIMPLE
  type: other
- evidence: Authorization = "WEV " + YourAPIKey + ":" + Signature
  header: Authorization
  how_to_obtain: Sign each request using HMAC‑SHA256 with your API key and secret key as described in the HMAC request signing documentation.
  location: header
  name: WEV
  type: other
slug: wevideo-authentication
source_filename: wevideo-authentication.yml
source_heading: Authentication Profile
source_url: https://www.wevideo.com/documentation/docs/api/generate-api-token
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.wevideo.com/documentation/docs/api/generate-api-token\nsources:\n- https://www.wevideo.com/documentation/docs/api/generate-api-token\n- https://www.wevideo.com/documentation/docs/concepts/authentication\n- https://www.wevideo.com/documentation/docs/api/generate-login-token-1\n- https://www.wevideo.com/documentation/docs/api/login-with-login-token-get-1\ndescription: Authentication methods for WeVideo API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'The returned token should be sent as an Authorization: Bearer <token> header.'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API token via POST /public/api-tokens/:userId\n- type: other\n  name: WEVSIMPLE\n  evidence: 'Include your API secret in the Authorization header: Authorization: WEVSIMPLE <YOUR_API_SECRET>'\n  location: header\n  header: Authorization\n  how_to_obtain: API\
  \ secret is provided by the WeVideo API solutions team when you register as a partner.\n- type: other\n  name: WEV\n  evidence: Authorization = \"WEV \" + YourAPIKey + \":\" + Signature\n  location: header\n  header: Authorization\n  how_to_obtain: Sign each request using HMAC‑SHA256 with your API key and secret key as described in the HMAC request signing documentation.\nnote: No OAuth2 flows are documented for WeVideo API.\ndocs: https://www.wevideo.com/documentation/docs/api/generate-api-token\n"
source_yaml_url: https://artifacts.apis.io/wevideo/authentication/wevideo-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Video
- Video Editing
- Education
- Interactive Video
- Video Creation
- E-Learning
---
