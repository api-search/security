---
anonymous_access: false
api_key_in: []
api_specs:
- filename: agioneos-com-openapi-generated.yml
  format: yaml
  label: AGI One Realtime API
  slug: agioneos-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agioneos-com/openapi/_ae-authored/agioneos-com-openapi-generated.yml
auth_types: []
description: Authentication uses an API key that is sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AGI One Realtime Authentication
name_suffix: Authentication
oauth_flows: []
overview: AGI One Realtime declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AGI One Realtime
provider_slug: agioneos-com
scheme_count: 1
schemes:
- evidence: 'HEADER Authorization: Bearer sk-agione-…'
  header: Authorization
  how_to_obtain: Create an sk‑agione‑… key in the developer platform after signing in with Google, Apple, GitHub or email, then keep it on your server.
  location: header
  name: API Key
  type: http-bearer
slug: agioneos-com-authentication
source_filename: agioneos-com-authentication.yml
source_heading: Authentication Profile
source_url: https://realtime.agioneos.com/developers
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://realtime.agioneos.com/developers\nsources:\n- https://realtime.agioneos.com/developers\ndescription: Authentication uses an API key that is sent as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'HEADER Authorization: Bearer sk-agione-…'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an sk‑agione‑… key in the developer platform after signing in with Google, Apple, GitHub or email, then keep it on your\n    server.\ndocs: https://realtime.agioneos.com/developers\n"
source_yaml_url: https://artifacts.apis.io/agioneos-com/authentication/agioneos-com-authentication.yml
summary_line: 1 scheme
tags:
- Voice API
- AI Voice
- WebRTC
- SDK
- Public Place Mode
---
