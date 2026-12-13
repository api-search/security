---
anonymous_access: false
api_key_in: []
auth_types: []
description: All PostSyncer API requests require authentication using an API key.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PostSyncer Authentication
name_suffix: Authentication
oauth_flows: []
overview: PostSyncer declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PostSyncer
provider_slug: postsyncer-com
scheme_count: 1
schemes:
- evidence: 'Include your API key in the `Authorization` header of all requests:'
  header: Authorization
  how_to_obtain: Create an API key in the PostSyncer dashboard under Settings → API and copy it immediately; it is shown only once.
  location: header
  name: API Key
  type: http-bearer
slug: postsyncer-com-authentication
source_filename: postsyncer-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.postsyncer.com/essentials/authentication.md
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.postsyncer.com/essentials/authentication.md\nsources:\n- https://docs.postsyncer.com/essentials/authentication.md\n- https://docs.postsyncer.com/oauth-delegation.md\n- https://docs.postsyncer.com/quickstart.md\ndescription: All PostSyncer API requests require authentication using an API key.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Include your API key in the `Authorization` header of all requests:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the PostSyncer dashboard under Settings → API and copy it immediately; it is shown only once.\nnote: No OAuth2 flows are described for standard API authentication; the OAuth delegation flow uses the same API key in a server‑to‑server request\n  but does not define an OAuth2 authorization code or client‑credentials flow.\ndocs: https://docs.postsyncer.com/essentials/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/postsyncer-com/authentication/postsyncer-com-authentication.yml
summary_line: 1 scheme
tags:
- Social Media
- Scheduling
- Automation
- Marketing
---
