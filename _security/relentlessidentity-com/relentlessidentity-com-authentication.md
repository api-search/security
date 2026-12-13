---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for Relentless Identity
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Relentless Identity Authentication
name_suffix: Authentication
oauth_flows: []
overview: Relentless Identity declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Relentless Identity
provider_slug: relentlessidentity-com
scheme_count: 1
schemes:
- evidence: Relentless Identity uses bearer tokens for direct REST and MCP access.
  header: Authorization
  how_to_obtain: Generate a token from the dashboard on the Personal Access Token page or buy an account‑less prepaid bundle through the x402 crypto payment flow.
  location: header
  name: Bearer
  type: http-bearer
slug: relentlessidentity-com-authentication
source_filename: relentlessidentity-com-authentication.yml
source_heading: Authentication Profile
source_url: https://relentlessidentity.com/docs/authentication
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://relentlessidentity.com/docs/authentication\nsources:\n- https://relentlessidentity.com/docs/authentication\n- https://relentlessidentity.com/docs/getting-started\ndescription: Authentication schemes for Relentless Identity\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Relentless Identity uses bearer tokens for direct REST and MCP access.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a token from the dashboard on the Personal Access Token page or buy an account‑less prepaid bundle through the x402\n    crypto payment flow.\ndocs: https://relentlessidentity.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/relentlessidentity-com/authentication/relentlessidentity-com-authentication.yml
summary_line: 1 scheme
tags:
- Identity
- Email
- Verification
- B2B
---
