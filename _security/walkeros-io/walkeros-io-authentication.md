---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for walkerOS destinations
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: walkerOS Flow Authentication
name_suffix: Authentication
oauth_flows: []
overview: walkerOS Flow declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: walkerOS Flow
provider_slug: walkeros-io
scheme_count: 1
schemes:
- evidence: 'A token in credentials replaces the username and password and travels as an Authorization: Bearer header.'
  header: Authorization
  location: header
  name: Bearer token
  type: http-bearer
slug: walkeros-io-authentication
source_filename: walkeros-io-authentication.yml
source_heading: Authentication Profile
source_url: https://www.walkeros.io/docs/apps/cli
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.walkeros.io/docs/apps/cli\nsources:\n- https://www.walkeros.io/docs/apps/cli\n- https://www.walkeros.io/docs/destinations/server/clickhouse\n- https://walkeros.io/docs/apps/cli\n- https://www.walkeros.io/docs/getting-started/deploy.md\ndescription: Authentication for walkerOS destinations\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'A token in credentials replaces the username and password and travels as an Authorization: Bearer header.'\n  location: header\n  header: Authorization\ndocs: https://www.walkeros.io/docs/apps/cli\n"
source_yaml_url: https://artifacts.apis.io/walkeros-io/authentication/walkeros-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Tag Management
- Open Source
- Analytics
- Data Infrastructure
---
