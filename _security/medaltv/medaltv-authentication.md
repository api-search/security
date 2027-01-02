---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for Medal.tv Auto Clipping API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Medal.tv Authentication
name_suffix: Authentication
oauth_flows: []
overview: Medal.tv declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Medal.tv
provider_slug: medaltv
scheme_count: 1
schemes:
- evidence: Send it in the publicKey header so Medal knows which game sent the event.
  header: publicKey
  how_to_obtain: Generate API key on the Auto clipping page and copy it (shown only once).
  location: header
  name: publicKey
  type: apiKey
slug: medaltv-authentication
source_filename: medaltv-authentication.yml
source_heading: Authentication Profile
source_url: https://medal.tv/portal/docs/auto-clipping/events
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://medal.tv/portal/docs/auto-clipping/events\nsources:\n- https://medal.tv/portal/docs/auto-clipping/events\n- https://medal.tv/portal/docs/auto-clipping\ndescription: Authentication for Medal.tv Auto Clipping API\nschemes:\n- type: apiKey\n  name: publicKey\n  evidence: Send it in the publicKey header so Medal knows which game sent the event.\n  location: header\n  header: publicKey\n  how_to_obtain: Generate API key on the Auto clipping page and copy it (shown only once).\ndocs: https://medal.tv/portal/docs/auto-clipping/events\n"
source_yaml_url: https://artifacts.apis.io/medaltv/authentication/medaltv-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Gaming
- Video
- Clip
- Free
- Cross-Platform
---
