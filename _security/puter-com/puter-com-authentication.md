---
anonymous_access: false
api_key_in: []
api_specs:
- filename: puter-com-openapi-generated.yml
  format: yaml
  label: Puter Technologies Inc. API
  slug: puter-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puter-com/openapi/_ae-authored/puter-com-openapi-generated.yml
auth_types: []
description: Authentication for Puter.js apps is handled via the Puter.js Auth API, which opens a secure popup for the user to sign in with their Puter account.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Puter Technologies Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: Puter Technologies Inc. declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Puter Technologies Inc.
provider_slug: puter-com
scheme_count: 1
schemes:
- evidence: Authenticate users with their Puter accounts in a single call.
  how_to_obtain: Call puter.auth.signIn() from a user‑initiated action; a secure popup handles the sign‑in and returns a session token.
  name: Puter.js Auth
  type: other
slug: puter-com-authentication
source_filename: puter-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.puter.com/recipes/keep-api-key-secret/index.md
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.puter.com/recipes/keep-api-key-secret/index.md\nsources:\n- https://docs.puter.com/recipes/keep-api-key-secret/index.md\n- https://developer.puter.com/tutorials/claude-oauth/\n- https://developer.puter.com/auth/\n- https://docs.puter.com/Auth/index.md\ndescription: Authentication for Puter.js apps is handled via the Puter.js Auth API, which opens a secure popup for the user to sign in with their\n  Puter account.\nschemes:\n- type: other\n  name: Puter.js Auth\n  evidence: Authenticate users with their Puter accounts in a single call.\n  how_to_obtain: Call puter.auth.signIn() from a user‑initiated action; a secure popup handles the sign‑in and returns a session token.\ndocs: https://docs.puter.com/recipes/keep-api-key-secret/index.md\n"
source_yaml_url: https://artifacts.apis.io/puter-com/authentication/puter-com-authentication.yml
summary_line: 1 scheme
tags:
- Cloud
- Productivity
- Collaboration
- Artificial Intelligence
- Developers
---
