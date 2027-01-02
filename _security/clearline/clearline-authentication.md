---
anonymous_access: false
api_key_in: []
api_specs:
- filename: clearline-openapi-generated.yml
  format: yaml
  label: Clearline API
  slug: clearline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearline/openapi/_ae-authored/clearline-openapi-generated.yml
auth_types: []
description: Authentication methods for Clearline API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Clearline Authentication
name_suffix: Authentication
oauth_flows: []
overview: Clearline declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Clearline
provider_slug: clearline
scheme_count: 2
schemes:
- evidence: 'Send your key in the x-api-key header:'
  header: x-api-key
  how_to_obtain: Create an API key in Settings → API, then copy the key from the Save your API key dialog.
  location: header
  name: API Key
  type: apiKey
- authorize_url: https://api.live.useclearline.com/.well-known/oauth-authorization-server (use discovery document to read actual endpoint)
  evidence: 'Send the access token in the Authorization header, with the Bearer prefix:'
  header: Authorization
  how_to_obtain: Obtain an access token via the OAuth Authorization Code flow (for web apps) or Client Credentials flow (for machine apps).
  location: header
  name: OAuth Access Token
  token_url: https://api.live.useclearline.com/auth/oauth2/token
  type: http-bearer
slug: clearline-authentication
source_filename: clearline-authentication.yml
source_heading: Authentication Profile
source_url: https://help.useclearline.com/developers/authentication
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.useclearline.com/developers/authentication\nsources:\n- https://help.useclearline.com/developers/authentication\n- https://help.useclearline.com/developers/api-keys\n- https://help.useclearline.com/developers/oauth/create-app\n- https://help.useclearline.com/developers/oauth/authorization-code\ndescription: Authentication methods for Clearline API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Send your key in the x-api-key header:'\n  location: header\n  header: x-api-key\n  how_to_obtain: Create an API key in Settings → API, then copy the key from the Save your API key dialog.\n- type: http-bearer\n  name: OAuth Access Token\n  evidence: 'Send the access token in the Authorization header, with the Bearer prefix:'\n  location: header\n  header: Authorization\n  token_url: https://api.live.useclearline.com/auth/oauth2/token\n  authorize_url: https://api.live.useclearline.com/.well-known/oauth-authorization-server\
  \ (use discovery document to read actual endpoint)\n  how_to_obtain: Obtain an access token via the OAuth Authorization Code flow (for web apps) or Client Credentials flow (for machine apps).\nnote: OAuth flows are described on separate pages; the exact token and authorization URLs are provided in the discovery document, and scopes are\n  defined per app permissions.\ndocs: https://help.useclearline.com/developers/authentication\n"
source_yaml_url: https://artifacts.apis.io/clearline/authentication/clearline-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- CRM
- Automotive
- Sales Automation
---
