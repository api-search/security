---
anonymous_access: false
api_key_in: []
auth_types: []
description: Each connection uses a per-user scoped token
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ShareMyPage Authentication
name_suffix: Authentication
oauth_flows: []
overview: ShareMyPage declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ShareMyPage
provider_slug: sharemypage-app
scheme_count: 1
schemes:
- evidence: Scoped tokens Each connection uses a per-user scoped token, so an AI tool only ever sees the pages it is allowed to see.
  header: Authorization
  location: header
  name: Bearer token
  type: http-bearer
slug: sharemypage-app-authentication
source_filename: sharemypage-app-authentication.yml
source_heading: Authentication Profile
source_url: https://sharemypage.app/docs/quickstart
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sharemypage.app/docs/quickstart\nsources:\n- https://sharemypage.app/docs/quickstart\ndescription: Each connection uses a per-user scoped token\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Scoped tokens Each connection uses a per-user scoped token, so an AI tool only ever sees the pages it is allowed to see.\n  location: header\n  header: Authorization\ndocs: https://sharemypage.app/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/sharemypage-app/authentication/sharemypage-app-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Dashboards
- Collaboration
- Content Management
- Team Productivity
---
