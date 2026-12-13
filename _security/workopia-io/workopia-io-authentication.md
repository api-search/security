---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Workopia MCP Jobs API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Workopia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Workopia declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Workopia
provider_slug: workopia-io
scheme_count: 1
schemes:
- evidence: 'Protocol: OAuth 2.1 with PKCE (S256)'
  flows:
  - authorization_code
  how_to_obtain: Sign in via the Workopia sign‑in page using email verification code, Google, LinkedIn, or GitHub. The client registers automatically via dynamic client registration (RFC 7591).
  name: OAuth 2.1 with PKCE
  scopes:
  - applications:read
  - applications:write
  - profile:read
  type: oauth2
slug: workopia-io-authentication
source_filename: workopia-io-authentication.yml
source_heading: Authentication Profile
source_url: https://workopia.io/docs/mcp-jobs
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://workopia.io/docs/mcp-jobs\nsources:\n- https://workopia.io/docs/mcp-jobs\ndescription: Authentication methods for Workopia MCP Jobs API\nschemes:\n- type: oauth2\n  name: OAuth 2.1 with PKCE\n  evidence: 'Protocol: OAuth 2.1 with PKCE (S256)'\n  flows:\n  - authorization_code\n  scopes:\n  - applications:read\n  - applications:write\n  - profile:read\n  how_to_obtain: Sign in via the Workopia sign‑in page using email verification code, Google, LinkedIn, or GitHub. The client registers automatically\n    via dynamic client registration (RFC 7591).\ndocs: https://workopia.io/docs/mcp-jobs\n"
source_yaml_url: https://artifacts.apis.io/workopia-io/authentication/workopia-io-authentication.yml
summary_line: 1 scheme
tags:
- Job Search
- Artificial Intelligence
- Hiring Data
- Remote Work
- Career Platform
---
