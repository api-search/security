---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Gravwell Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gravwell declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Gravwell
provider_slug: gravwell
scheme_count: 1
schemes:
- evidence: The token system is leveraged by providing the token in the Gravwell-Token header for all HTTP API requests.
  header: Gravwell-Token
  location: header
  name: Gravwell-Token
  type: apiKey
slug: gravwell-authentication
source_filename: gravwell-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.gravwell.io/tokens/tokens.html
source_yaml: "generated: '2026-12-03'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.gravwell.io/tokens/tokens.html\nsources:\n- https://docs.gravwell.io/tokens/tokens.html\n- https://docs.gravwell.io/quickstart/checklist.html\n- https://docs.gravwell.io/quickstart/downloads.html\n- https://docs.gravwell.io/quickstart/quickstart.html\nschemes:\n- type: apiKey\n  name: Gravwell-Token\n  evidence: The token system is leveraged by providing the token in the Gravwell-Token header for all HTTP API requests.\n  location: header\n  header: Gravwell-Token\ndocs: https://docs.gravwell.io/tokens/tokens.html\n"
source_yaml_url: https://artifacts.apis.io/gravwell/authentication/gravwell-authentication.yml
summary_line: 1 scheme
tags:
- Security
- Data Platform
- SIEM Alternative
- Log Management
- Real-Time Analytics
---
