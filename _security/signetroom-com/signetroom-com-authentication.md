---
anonymous_access: true
api_key_in: []
api_specs:
- filename: openapi.json
  format: json
  label: SignetRoom Public API
  slug: signetroom-public-api
  spec_type: OpenAPI
  url: https://signetroom.com/openapi.json
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: SignetRoom Authentication
name_suffix: Authentication
oauth_flows: []
overview: SignetRoom declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SignetRoom
provider_slug: signetroom-com
scheme_count: 1
schemes:
- applies_to:
  - GET /api/check
  - GET /badge/{domain}.svg
  description: 'The documented public posture-check API is a keyless public endpoint with CORS "*". The llms.txt states: "Auth: None required (CORS * keyless public endpoint)". No API key, bearer token, OAuth2 scheme or signed request is declared in the published OpenAPI 3.1 contract at https://signetroom.com/openapi.json.'
  type: none
slug: signetroom-com-authentication
source_filename: signetroom-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://signetroom.com/llms.txt\nname: SignetRoom authentication\nschemes:\n  - type: none\n    description: >-\n      The documented public posture-check API is a keyless public endpoint with\n      CORS \"*\". The llms.txt states: \"Auth: None required (CORS * keyless public\n      endpoint)\". No API key, bearer token, OAuth2 scheme or signed request is\n      declared in the published OpenAPI 3.1 contract at\n      https://signetroom.com/openapi.json.\n    applies_to:\n      - GET /api/check\n      - GET /badge/{domain}.svg\nnotes: >-\n  The llms.txt lists additional non-contract endpoints — Clickwrap NDA unlock,\n  InfoSec Dossier export, Trust Room JSON — that act on buyer-scoped trust rooms;\n  the docs do not publish how they are authenticated and they are NOT declared\n  in the OpenAPI, so no authentication assertion is made for them. The\n  Streamable-HTTP MCP endpoint at https://signetroom.com/mcp advertises itself\n\
  \  in its initialize response as a \"stateless keyless SignetRoom MCP server\".\n"
source_yaml_url: https://artifacts.apis.io/signetroom-com/authentication/signetroom-com-authentication.yml
summary_line: 1 scheme
tags:
- Trust Center
- Security Compliance
- NDA
- GDPR Article 28
- Sub Processors
- SOC 2
- Security Headers
- Vendor Risk
- Security.txt
---
