---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for Remix API uses a Bearer token passed in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Remix Authentication
name_suffix: Authentication
oauth_flows: []
overview: Remix declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Remix
provider_slug: remix-gg
scheme_count: 1
schemes:
- evidence: '-H "Authorization: Bearer remix_key_your_api_key"'
  header: Authorization
  how_to_obtain: Obtain an API key from the Remix API console.
  location: header
  name: API Key
  type: http-bearer
slug: remix-gg-authentication
source_filename: remix-gg-authentication.yml
source_heading: Authentication Profile
source_url: https://remix.gg/docs/quickstart
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://remix.gg/docs/quickstart\nsources:\n- https://remix.gg/docs/quickstart\n- https://docs.remix.gg/docs/quickstart\ndescription: Authentication for Remix API uses a Bearer token passed in the Authorization header.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: '-H \"Authorization: Bearer remix_key_your_api_key\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain an API key from the Remix API console.\nnote: No other authentication schemes (apiKey, oauth2, http-basic, jwt, hmac, mtls, other) are documented on the provided pages.\ndocs: https://remix.gg/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/remix-gg/authentication/remix-gg-authentication.yml
summary_line: 1 scheme
tags:
- Gaming
- Platform
- Multiplayer
- Community
- Creators
---
