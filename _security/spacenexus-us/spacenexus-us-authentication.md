---
anonymous_access: false
api_key_in: []
api_specs:
- filename: spacenexus-us-openapi-generated.yml
  format: yaml
  label: SpaceNexus API
  slug: spacenexus-us-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacenexus-us/openapi/_ae-authored/spacenexus-us-openapi-generated.yml
auth_types: []
description: Authentication for the SpaceNexus API is performed with an API key that can be sent either as a Bearer token in the Authorization header or as a custom X‑API‑Key header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SpaceNexus Authentication
name_suffix: Authentication
oauth_flows: []
overview: SpaceNexus declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SpaceNexus
provider_slug: spacenexus-us
scheme_count: 2
schemes:
- evidence: 'Send it as Authorization: Bearer snx_... or X-API-Key: snx_... , from a server or a script, never from a web page.'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
- evidence: 'Send it as Authorization: Bearer snx_... or X-API-Key: snx_... , from a server or a script, never from a web page.'
  header: X-API-Key
  location: header
  name: X-API-Key
  type: apiKey
slug: spacenexus-us-authentication
source_filename: spacenexus-us-authentication.yml
source_heading: Authentication Profile
source_url: https://spacenexus.us/developer/api
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://spacenexus.us/developer/api\nsources:\n- https://spacenexus.us/developer/api\ndescription: Authentication for the SpaceNexus API is performed with an API key that can be sent either as a Bearer token in the Authorization\n  header or as a custom X‑API‑Key header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send it as Authorization: Bearer snx_... or X-API-Key: snx_... , from a server or a script, never from a web page.'\n  location: header\n  header: Authorization\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Send it as Authorization: Bearer snx_... or X-API-Key: snx_... , from a server or a script, never from a web page.'\n  location: header\n  header: X-API-Key\nnote: Create a free account (or sign in), verify your email, then open My Desk → API keys and create a key. The key is shown once; copy it and\n  use it as shown above.\ndocs: https://spacenexus.us/developer/api\n"
source_yaml_url: https://artifacts.apis.io/spacenexus-us/authentication/spacenexus-us-authentication.yml
summary_line: 2 schemes
tags:
- Space
- Data
- Analytics
- Launches
- Markets
---
