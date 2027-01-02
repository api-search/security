---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for Riven AI API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Riven AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Riven AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Riven AI
provider_slug: rivenai-io
scheme_count: 1
schemes:
- evidence: Every API request is authenticated with a bearer key.
  header: Authorization
  how_to_obtain: Mint a developer key via POST /v1/keys/developer using a Riven sign‑in token, or mint a guest key via POST /v1/keys/guest.
  location: header
  name: Riven API Key
  type: http-bearer
slug: rivenai-io-authentication
source_filename: rivenai-io-authentication.yml
source_heading: Authentication Profile
source_url: https://rivenai.io/docs/auth
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rivenai.io/docs/auth\nsources:\n- https://rivenai.io/docs/auth\n- https://rivenai.io/docs/core-platform/riven-console\n- https://rivenai.io/pricing\n- https://rivenai.io/learn/llm-token-pricing\ndescription: Authentication schemes for Riven AI API\nschemes:\n- type: http-bearer\n  name: Riven API Key\n  evidence: Every API request is authenticated with a bearer key.\n  location: header\n  header: Authorization\n  how_to_obtain: Mint a developer key via POST /v1/keys/developer using a Riven sign‑in token, or mint a guest key via POST /v1/keys/guest.\ndocs: https://rivenai.io/docs/auth\n"
source_yaml_url: https://artifacts.apis.io/rivenai-io/authentication/rivenai-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI
- Platform
- Enterprise
- Workspace
---
