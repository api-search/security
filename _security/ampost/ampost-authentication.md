---
anonymous_access: false
api_key_in: []
auth_types: []
description: All API requests require a valid API key passed as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Ampost Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ampost declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Ampost
provider_slug: ampost
scheme_count: 1
schemes:
- evidence: All API requests require a valid API key passed as a Bearer token in the Authorization header.
  header: Authorization
  location: header
  name: Bearer token
  type: http-bearer
slug: ampost-authentication
source_filename: ampost-authentication.yml
source_heading: Authentication Profile
source_url: https://ampost.io/docs#authentication
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://ampost.io/docs#authentication\nsources:\n- https://ampost.io/docs#authentication\n- https://ampost.io/docs#quickstart\n- https://ampost.io/docs/mcp/cursor\ndescription: All API requests require a valid API key passed as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: All API requests require a valid API key passed as a Bearer token in the Authorization header.\n  location: header\n  header: Authorization\ndocs: https://ampost.io/docs#authentication\n"
source_yaml_url: https://artifacts.apis.io/ampost/authentication/ampost-authentication.yml
summary_line: 1 scheme
tags:
- Social Media API
- Unified Publishing
- Developers
- AI Agents
- Software-as-a-Service
- Agencies
- OAuth
- Scheduling
---
