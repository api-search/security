---
anonymous_access: false
api_key_in: []
auth_types: []
description: 'Authentication for MedAI Tools supports two modes: Open Mode (no authentication) and EkaCare OAuth (OIDC flow or direct token).'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ekacare Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ekacare declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Ekacare
provider_slug: ekacare
scheme_count: 2
schemes:
- evidence: Authenticate via Eka’s OIDC provider (`accounts.eka.care`). Required for the hosted remote server at `medai-tools.eka.care`.
  how_to_obtain: Contact ekaconnect@eka.care to obtain a client ID and secret for self‑hosted deployments.
  name: EkaCare OAuth
  type: oauth2
- evidence: Pass a raw Eka API token via the `Authorization` header. The server validates it against `api.eka.care`.
  header: Authorization
  how_to_obtain: Obtain a raw Eka API token from Eka (e.g., via your Eka account).
  location: header
  name: Direct Eka Token
  type: http-bearer
slug: ekacare-authentication
source_filename: ekacare-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.eka.care/docs/datasets/build-with-ai/mcp-server/authentication.md
source_yaml: "generated: '2026-12-01'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.eka.care/docs/datasets/build-with-ai/mcp-server/authentication.md\nsources:\n- https://developer.eka.care/docs/datasets/build-with-ai/mcp-server/authentication.md\n- https://developer.eka.care/docs/datasets/build-with-ai/mcp-server/authentication\n- https://developer.eka.care/docs/auth/invite-flow.md\n- https://developer.eka.care/docs/auth/byoa.md\ndescription: 'Authentication for MedAI Tools supports two modes: Open Mode (no authentication) and EkaCare OAuth (OIDC flow or direct token).'\nschemes:\n- type: oauth2\n  name: EkaCare OAuth\n  evidence: Authenticate via Eka’s OIDC provider (`accounts.eka.care`). Required for the hosted remote server at `medai-tools.eka.care`.\n  how_to_obtain: Contact ekaconnect@eka.care to obtain a client ID and secret for self‑hosted deployments.\n- type: http-bearer\n  name: Direct Eka Token\n  evidence: Pass a raw Eka API token\
  \ via the `Authorization` header. The server validates it against `api.eka.care`.\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a raw Eka API token from Eka (e.g., via your Eka account).\ndocs: https://developer.eka.care/docs/datasets/build-with-ai/mcp-server/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/ekacare/authentication/ekacare-authentication.yml
summary_line: 2 schemes
tags:
- Electronic Health Records
- Clinical Decision Support
- Health AI
- Healthcare Platform
- Developer APIs
- ABDM
- Patient Engagement
---
