---
anonymous_access: false
api_key_in: []
auth_types: []
description: OAuth2 authentication via browser sign‑in
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: OnePrism Authentication
name_suffix: Authentication
oauth_flows: []
overview: OnePrism declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: OnePrism
provider_slug: oneprism-io
scheme_count: 1
schemes:
- evidence: The --auth oauth flag tells Kimi to open a browser and sign you in with the account you already have.
  flows:
  - authorization_code
  how_to_obtain: Run the client with the `--auth oauth` flag; a browser window opens for the user to sign in and the client caches the resulting token.
  name: OAuth
  type: oauth2
slug: oneprism-io-authentication
source_filename: oneprism-io-authentication.yml
source_heading: Authentication Profile
source_url: https://oneprism.io/docs/after-effects/connect/kimi
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://oneprism.io/docs/after-effects/connect/kimi\nsources:\n- https://oneprism.io/docs/after-effects/connect/kimi\n- https://oneprism.io/docs/after-effects/connect/deepseek\n- https://oneprism.io/docs/premiere-pro/connect/kimi\n- https://oneprism.io/docs/premiere-pro/connect/deepseek\ndescription: OAuth2 authentication via browser sign‑in\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: The --auth oauth flag tells Kimi to open a browser and sign you in with the account you already have.\n  flows:\n  - authorization_code\n  how_to_obtain: Run the client with the `--auth oauth` flag; a browser window opens for the user to sign in and the client caches the resulting\n    token.\ndocs: https://oneprism.io/docs/after-effects/connect/kimi\n"
source_yaml_url: https://artifacts.apis.io/oneprism-io/authentication/oneprism-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- Adobe After Effects
- Premiere Pro
- Motion Graphics
- Video Editing
- AI Agents
---
