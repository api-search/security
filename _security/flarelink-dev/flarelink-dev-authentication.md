---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication is performed via a session cookie that the browser includes automatically on each request.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Flarelink Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flarelink declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Flarelink
provider_slug: flarelink-dev
scheme_count: 1
schemes:
- evidence: 'Browser + server safe — flarelink.auth.* never needs the service key. Every call sends credentials: ''include'' , so the browser carries the session cookie automatically.'
  header: Cookie
  location: header
  name: session cookie
  type: other
slug: flarelink-dev-authentication
source_filename: flarelink-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://flarelink.dev/docs/oauth
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://flarelink.dev/docs/oauth\nsources:\n- https://flarelink.dev/docs/oauth\n- https://flarelink.dev/docs/auth\n- https://flarelink.dev/docs/custom-domain\n- https://flarelink.dev/docs/rotate-r2\ndescription: Authentication is performed via a session cookie that the browser includes automatically on each request.\nschemes:\n- type: other\n  name: session cookie\n  evidence: 'Browser + server safe — flarelink.auth.* never needs the service key. Every call sends credentials: ''include'' , so the browser\n    carries the session cookie automatically.'\n  location: header\n  header: Cookie\ndocs: https://flarelink.dev/docs/oauth\n"
source_yaml_url: https://artifacts.apis.io/flarelink-dev/authentication/flarelink-dev-authentication.yml
summary_line: 1 scheme
tags:
- Backend
- Cloudflare
- Authentication
- Database
- Storage
- Email
---
