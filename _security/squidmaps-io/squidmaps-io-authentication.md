---
anonymous_access: false
api_key_in: []
auth_types:
- apiKey
description: Authentication uses API keys sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: squidmaps Authentication
name_suffix: Authentication
oauth_flows: []
overview: squidmaps secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: squidmaps
provider_slug: squidmaps-io
scheme_count: 1
schemes:
- evidence: 'Send the key with every request: text Copy Authorization: Bearer sqm_...'
  header: Authorization
  how_to_obtain: Create an API key in Apps & API; the secret is shown once.
  location: header
  name: Authorization
  type: apiKey
slug: squidmaps-io-authentication
source_filename: squidmaps-io-authentication.yml
source_heading: Authentication Profile
source_url: https://squidmaps.io/docs/api/maps
source_yaml: "generated: '2026-12-31'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://squidmaps.io/docs/api/maps\nsources:\n- https://squidmaps.io/docs/api/maps\n- https://squidmaps.io/docs/get-started\ndescription: Authentication uses API keys sent as a Bearer token in the Authorization header.\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: 'Send the key with every request: text Copy Authorization: Bearer sqm_...'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Apps & API; the secret is shown once.\ndocs: https://squidmaps.io/docs/api/maps\n"
source_yaml_url: https://artifacts.apis.io/squidmaps-io/authentication/squidmaps-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Mapping
- GIS
- Visualization
- FreeTool
- WebApp
---
