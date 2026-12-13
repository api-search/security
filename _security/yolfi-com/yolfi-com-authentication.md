---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Yolfi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Yolfi declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Yolfi
provider_slug: yolfi-com
scheme_count: 1
schemes:
- evidence: Let the MCP host discover OAuth metadata, register its client, and perform Authorization Code + PKCE.
  flows:
  - authorization_code
  how_to_obtain: The MCP host discovers OAuth metadata, registers its client, and performs the Authorization Code + PKCE flow.
  name: OAuth
  type: oauth2
slug: yolfi-com-authentication
source_filename: yolfi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.yolfi.com/en/agent-kit/connections
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.yolfi.com/en/agent-kit/connections\nsources:\n- https://docs.yolfi.com/en/agent-kit/connections\n- https://docs.yolfi.com/en/webhooks/webhook-signatures\n- https://docs.yolfi.com/en\n- https://docs.yolfi.com/en/checkout/quickstart\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: Let the MCP host discover OAuth metadata, register its client, and perform Authorization Code + PKCE.\n  flows:\n  - authorization_code\n  how_to_obtain: The MCP host discovers OAuth metadata, registers its client, and performs the Authorization Code + PKCE flow.\ndocs: https://docs.yolfi.com/en/agent-kit/connections\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/yolfi-com/authentication/yolfi-com-authentication.yml
summary_line: 1 scheme
tags:
- Cryptocurrency
- Payments
- Non-custodial
- Software-as-a-Service
---
