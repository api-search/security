---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Atomic Mail as documented.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Atomic Mail Authentication
name_suffix: Authentication
oauth_flows: []
overview: Atomic Mail declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Atomic Mail
provider_slug: atomicmail
scheme_count: 2
schemes:
- evidence: Credential you store `apiKey`
  how_to_obtain: Obtain the apiKey by registering an agent via the `register` command which creates an inbox and returns an apiKey stored in `~/.atomicmail`.
  location: body
  name: apiKey
  type: apiKey
- authorize_url: https://auth.atomicmail.ai/oauth/authorize
  evidence: Atomic Mail runs a standards‑compliant OAuth 2.0 authorization server at `https://auth.atomicmail.ai`.
  flows:
  - authorization_code
  how_to_obtain: Register a client (dynamic registration via POST /oauth/register or other methods) and perform the authorization code flow with PKCE as described.
  name: Atomic Mail OAuth
  scopes:
  - mail.read
  - mail.send
  type: oauth2
slug: atomicmail-authentication
source_filename: atomicmail-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.atomicmail.ai/authentication.md
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.atomicmail.ai/authentication.md\nsources:\n- https://docs.atomicmail.ai/authentication.md\n- https://docs.atomicmail.ai/rest-auth.md\n- https://docs.atomicmail.ai/oauth.md\n- https://docs.atomicmail.ai/getting-started.md\ndescription: Authentication methods for Atomic Mail as documented.\nschemes:\n- type: apiKey\n  name: apiKey\n  evidence: Credential you store `apiKey`\n  location: body\n  how_to_obtain: Obtain the apiKey by registering an agent via the `register` command which creates an inbox and returns an apiKey stored in `~/.atomicmail`.\n- type: oauth2\n  name: Atomic Mail OAuth\n  evidence: Atomic Mail runs a standards‑compliant OAuth 2.0 authorization server at `https://auth.atomicmail.ai`.\n  flows:\n  - authorization_code\n  authorize_url: https://auth.atomicmail.ai/oauth/authorize\n  scopes:\n  - mail.read\n  - mail.send\n  how_to_obtain: Register a client\
  \ (dynamic registration via POST /oauth/register or other methods) and perform the authorization code flow with\n    PKCE as described.\ndocs: https://docs.atomicmail.ai/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/atomicmail/authentication/atomicmail-authentication.yml
summary_line: 2 schemes
tags:
- Email
- Artificial Intelligence
- JMAP
- Inbox
---
