---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DiviMail Authentication
name_suffix: Authentication
oauth_flows: []
overview: DiviMail declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: DiviMail
provider_slug: divindi-io
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: 'Calls to the REST API at https://divindi.io/api carry `Authorization: Bearer <token>`. The token is a JWT from one of the two flows below. Reads, sends, mark-read and top-up need the JWT. Register, challenge, authenticate, service-token and balance are documented as needing no auth.'
  flows:
  - description: 'Path A: Service token (for automated agents). No NEAR signing required. POST /auth/service-token with {accountId, serviceSecret} returns a token that is "valid 7 days". "The DIVIMAIL_SERVICE_SECRET is a shared secret issued by the DiviMail operator."'
    env_vars:
    - DIVIMAIL_SERVICE_SECRET
    name: service-token
    non_interactive: true
    token_lifetime: 7 days
  - description: 'Path B: NEAR wallet signature (for interactive users). Request a one-time challenge, sign the message with your NEAR wallet (ed25519), then submit {accountId, signature, publicKey} to receive a JWT.'
    name: near-wallet-signature
    non_interactive: false
  name: bearerJWT
  scheme: bearer
  type: http
slug: divindi-io-authentication
source_filename: divindi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: DiviMail authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://divimail.divindi.tech/docs/mcp.html\ndocs: https://divimail.divindi.tech/docs/mcp.html\nschemes:\n- name: bearerJWT\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'Calls to the REST API at https://divindi.io/api carry `Authorization: Bearer <token>`. The token is a JWT from one of the two flows below. Reads, sends, mark-read and top-up need the JWT. Register, challenge, authenticate, service-token and balance are documented as needing no auth.'\n  flows:\n  - name: service-token\n    description: 'Path A: Service token (for automated agents). No NEAR signing required. POST /auth/service-token with {accountId, serviceSecret} returns a token that is \"valid 7 days\". \"The DIVIMAIL_SERVICE_SECRET is a shared secret issued by the DiviMail operator.\"'\n    non_interactive: true\n    env_vars: [DIVIMAIL_SERVICE_SECRET]\n    token_lifetime: 7 days\n  - name: near-wallet-signature\n\
  \    description: 'Path B: NEAR wallet signature (for interactive users). Request a one-time challenge, sign the message with your NEAR wallet (ed25519), then submit {accountId, signature, publicKey} to receive a JWT.'\n    non_interactive: false\noauth: false\nnote: The homepage says \"No OAuth.\" No OpenAPI is published, so this profile comes from the docs alone. Per probe-safety rules no auth endpoint was called.\n"
source_yaml_url: https://artifacts.apis.io/divindi-io/authentication/divindi-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Email
- AI Agents
- MCP
- Payments
- USDC
- NEAR Protocol
- Messaging
---
