---
anonymous_access: false
api_key_in: []
auth_types: []
description: 'Ubiq supports two authentication models: API‑Key based access and self‑signed JWTs (Bearer token).'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Ubiq Security Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ubiq Security declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Ubiq Security
provider_slug: ubiq-security
scheme_count: 1
schemes:
- evidence: Identity API keys are the default mechanism for authenticating applications and services with Ubiq.
  how_to_obtain: Create and manage API keys via the Ubiq Dashboard.
  name: Ubiq API Key
  type: apiKey
slug: ubiq-security-authentication
source_filename: ubiq-security-authentication.yml
source_heading: Authentication Profile
source_url: https://dev.ubiqsecurity.com/docs/access-authentication-models.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://dev.ubiqsecurity.com/docs/access-authentication-models.md\nsources:\n- https://dev.ubiqsecurity.com/docs/access-authentication-models.md\n- https://dev.ubiqsecurity.com/docs/custom-self-signed-idp-integration.md\n- https://dev.ubiqsecurity.com/docs/access-authentication-models\n- https://dev.ubiqsecurity.com/docs/api-keys\ndescription: 'Ubiq supports two authentication models: API‑Key based access and self‑signed JWTs (Bearer token).'\nschemes:\n- type: apiKey\n  name: Ubiq API Key\n  evidence: Identity API keys are the default mechanism for authenticating applications and services with Ubiq.\n  how_to_obtain: Create and manage API keys via the Ubiq Dashboard.\ndocs: https://dev.ubiqsecurity.com/docs/access-authentication-models.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/ubiq-security/authentication/ubiq-security-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Data Security
- Encryption
- Tokenization
- Data Masking
- Post-Quantum Cryptography
- Key Management
- Identity
---
