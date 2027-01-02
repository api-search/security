---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication uses a Bearer token sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SailSync Authentication
name_suffix: Authentication
oauth_flows: []
overview: SailSync declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SailSync
provider_slug: sailsync-io
scheme_count: 1
schemes:
- evidence: '--header "Authorization: Bearer ${ SAILSYNC_API_TOKEN }"'
  header: Authorization
  how_to_obtain: Create a token via the Open API & agent connections page; the token is shown once and stored as SAILSYNC_API_TOKEN.
  location: header
  name: Bearer
  type: http-bearer
slug: sailsync-io-authentication
source_filename: sailsync-io-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.sailsync.io/quickstart.html
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.sailsync.io/quickstart.html\nsources:\n- https://developer.sailsync.io/quickstart.html\ndescription: Authentication uses a Bearer token sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: '--header \"Authorization: Bearer ${ SAILSYNC_API_TOKEN }\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a token via the Open API & agent connections page; the token is shown once and stored as SAILSYNC_API_TOKEN.\ndocs: https://developer.sailsync.io/quickstart.html\n"
source_yaml_url: https://artifacts.apis.io/sailsync-io/authentication/sailsync-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
---
