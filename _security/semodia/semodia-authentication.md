---
anonymous_access: false
api_key_in: []
auth_types: []
description: Semodia Platform uses an API key passed in the request header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Semodia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Semodia declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Semodia
provider_slug: semodia
scheme_count: 1
schemes:
- evidence: To use the REST API as a user of the Semodia Platform, the corresponding HTTP client requires an X-API key in the header.
  header: x-api-key
  how_to_obtain: Log in to your Semodia Platform account, open your profile view, switch to the "API Key" section and click "Create API Key".
  location: header
  name: API Key
  type: apiKey
slug: semodia-authentication
source_filename: semodia-authentication.yml
source_heading: Authentication Profile
source_url: https://dev.mtp.semodia.com/docs/get-api-key/
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://dev.mtp.semodia.com/docs/get-api-key/\nsources:\n- https://dev.mtp.semodia.com/docs/get-api-key/\n- https://dev.mtp.semodia.com/docs/intro/\ndescription: Semodia Platform uses an API key passed in the request header.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: To use the REST API as a user of the Semodia Platform, the corresponding HTTP client requires an X-API key in the header.\n  location: header\n  header: x-api-key\n  how_to_obtain: Log in to your Semodia Platform account, open your profile view, switch to the \"API Key\" section and click \"Create API Key\".\nnote: No OAuth2, HTTP Bearer, HTTP Basic, JWT, HMAC, mTLS, or other authentication schemes are documented on the provided pages.\ndocs: https://dev.mtp.semodia.com/docs/get-api-key/\n"
source_yaml_url: https://artifacts.apis.io/semodia/authentication/semodia-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Engineering
- Modular
- Knowledge Graph
- Manufacturing
---
