---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Recruitee APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Huuuge Games Authentication
name_suffix: Authentication
oauth_flows: []
overview: Huuuge Games declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Huuuge Games
provider_slug: huuuge-games
scheme_count: 2
schemes:
- evidence: 'In order to use the Careers Site API, a client (any application that would like to use the API) needs to authenticate first with a header:'
  header: X-Careers-Sites-Token
  how_to_obtain: Generate API Token via Settings > Apps and plugins > Careers API tokens and copy the token.
  location: header
  name: X-Careers-Sites-Token
  type: apiKey
- evidence: 'In order to use the ATS API, a client (any application that would like to use the API) needs to authenticate first with a header `Authorization: Bearer <token>`'
  header: Authorization
  how_to_obtain: Generate personal API Token via Settings > Personal API Tokens and copy the token.
  location: header
  name: Authorization
  type: http-bearer
slug: huuuge-games-authentication
source_filename: huuuge-games-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.recruitee.com/reference/authentication-1.md
source_yaml: "generated: '2026-12-03'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.recruitee.com/reference/authentication-1.md\nsources:\n- https://docs.recruitee.com/reference/authentication-1.md\n- https://docs.recruitee.com/reference/getting-started.md\n- https://docs.recruitee.com/reference/quickstart.md\ndescription: Authentication methods for Recruitee APIs\nschemes:\n- type: apiKey\n  name: X-Careers-Sites-Token\n  evidence: 'In order to use the Careers Site API, a client (any application that would like to use the API) needs to authenticate first with\n    a header:'\n  location: header\n  header: X-Careers-Sites-Token\n  how_to_obtain: Generate API Token via Settings > Apps and plugins > Careers API tokens and copy the token.\n- type: http-bearer\n  name: Authorization\n  evidence: 'In order to use the ATS API, a client (any application that would like to use the API) needs to authenticate first with a header\n    `Authorization: Bearer <token>`'\n\
  \  location: header\n  header: Authorization\n  how_to_obtain: Generate personal API Token via Settings > Personal API Tokens and copy the token.\ndocs: https://docs.recruitee.com/reference/authentication-1.md\n"
source_yaml_url: https://artifacts.apis.io/huuuge-games/authentication/huuuge-games-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Gaming
- Mobile
- Social
- Free-to-Play
---
