---
anonymous_access: false
api_key_in: []
api_specs:
- filename: webshare-io-openapi-generated.yml
  format: yaml
  label: Webshare API
  slug: webshare-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webshare-io/openapi/_ae-authored/webshare-io-openapi-generated.yml
auth_types: []
description: Webshare uses API keys passed in the Authorization header with the prefix "Token".
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Webshare Authentication
name_suffix: Authentication
oauth_flows: []
overview: Webshare declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Webshare
provider_slug: webshare-io
scheme_count: 1
schemes:
- evidence: 'headers = { "Authorization" : "Token APIKEY" }'
  header: Authorization
  how_to_obtain: Create an API key via the dashboard or the Create API key endpoint.
  location: header
  name: Authorization
  type: http-bearer
slug: webshare-io-authentication
source_filename: webshare-io-authentication.yml
source_heading: Authentication Profile
source_url: https://apidocs.webshare.io/apikeys
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://apidocs.webshare.io/apikeys\nsources:\n- https://apidocs.webshare.io/apikeys\n- https://apidocs.webshare.io/apikeys/create\n- https://apidocs.webshare.io/apikeys/update\n- https://apidocs.webshare.io/apikeys/retrieve\ndescription: Webshare uses API keys passed in the Authorization header with the prefix \"Token\".\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'headers = { \"Authorization\" : \"Token APIKEY\" }'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key via the dashboard or the Create API key endpoint.\nnote: No OAuth2 flows or other authentication methods are documented on the provided pages.\ndocs: https://apidocs.webshare.io/apikeys\n"
source_yaml_url: https://artifacts.apis.io/webshare-io/authentication/webshare-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Proxy
- Data Collection
- Software-as-a-Service
---
