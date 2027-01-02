---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kestroll-openapi-generated.yml
  format: yaml
  label: Kestroll API
  slug: kestroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kestroll/openapi/_ae-authored/kestroll-openapi-generated.yml
auth_types: []
description: Kestroll uses an OAuth device authorization flow to obtain an access token (API key) which is then sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Kestroll Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kestroll declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Kestroll
provider_slug: kestroll
scheme_count: 1
schemes:
- authorize_url: https://api.kestroll.com/oauth/device_authorization
  evidence: 'Authorization: Bearer $KEY'
  header: Authorization
  how_to_obtain: Register a client via https://api.kestroll.com/oauth/register, then start a device flow with https://api.kestroll.com/oauth/device_authorization, have the user approve the code, and poll https://api.kestroll.com/oauth/token for the access token.
  location: header
  name: Bearer
  token_url: https://api.kestroll.com/oauth/token
  type: http-bearer
slug: kestroll-authentication
source_filename: kestroll-authentication.yml
source_heading: Authentication Profile
source_url: https://www.kestroll.com/docs/agent-quickstart
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.kestroll.com/docs/agent-quickstart\nsources:\n- https://www.kestroll.com/docs/agent-quickstart\ndescription: Kestroll uses an OAuth device authorization flow to obtain an access token (API key) which is then sent as a Bearer token in the\n  Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Authorization: Bearer $KEY'\n  location: header\n  header: Authorization\n  token_url: https://api.kestroll.com/oauth/token\n  authorize_url: https://api.kestroll.com/oauth/device_authorization\n  how_to_obtain: Register a client via https://api.kestroll.com/oauth/register, then start a device flow with https://api.kestroll.com/oauth/device_authorization,\n    have the user approve the code, and poll https://api.kestroll.com/oauth/token for the access token.\ndocs: https://www.kestroll.com/docs/agent-quickstart\n"
source_yaml_url: https://artifacts.apis.io/kestroll/authentication/kestroll-authentication.yml
summary_line: 1 scheme
tags:
- Video Editing
- Artificial Intelligence
- Motion Graphics
---
