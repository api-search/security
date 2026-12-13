---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sandscale-dev-openapi-generated.yml
  format: yaml
  label: Sandscale API
  slug: sandscale-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandscale-dev/openapi/_ae-authored/sandscale-dev-openapi-generated.yml
auth_types: []
description: Authentication methods for Sandscale API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sandscale Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sandscale declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Sandscale
provider_slug: sandscale-dev
scheme_count: 2
schemes:
- evidence: 'Send the key as a bearer token:'
  header: Authorization
  how_to_obtain: Create one in the console under your account settings, or with the API from a signed‑in session.
  location: header
  name: Personal API Key
  type: http-bearer
- evidence: 'The console and the CLI sign you in at `auth.sandscale.dev` with OAuth 2.0 and OpenID Connect: the authorization code flow with PKCE in a browser, or the device authorization grant (`sandscale login --device`).'
  header: Authorization
  how_to_obtain: Sign in via the web console or CLI; the flow uses the OpenID discovery document at `https://auth.sandscale.dev/.well-known/openid-configuration`.
  location: header
  name: Your own sign‑in
  type: oauth2
slug: sandscale-dev-authentication
source_filename: sandscale-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://sandscale.dev/docs/api/authentication.md
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sandscale.dev/docs/api/authentication.md\nsources:\n- https://sandscale.dev/docs/api/authentication.md\n- https://sandscale.dev/docs/reference/api/account.md\n- https://sandscale.dev/docs/reference/api/sign-in.md\n- https://sandscale.dev/blog/cline-with-a-remote-mcp-sandbox.md\ndescription: Authentication methods for Sandscale API\nschemes:\n- type: http-bearer\n  name: Personal API Key\n  evidence: 'Send the key as a bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create one in the console under your account settings, or with the API from a signed‑in session.\n- type: oauth2\n  name: Your own sign‑in\n  evidence: 'The console and the CLI sign you in at `auth.sandscale.dev` with OAuth 2.0 and OpenID Connect: the authorization code flow with PKCE\n    in a browser, or the device authorization grant (`sandscale login --device`).'\n  location:\
  \ header\n  header: Authorization\n  how_to_obtain: Sign in via the web console or CLI; the flow uses the OpenID discovery document at `https://auth.sandscale.dev/.well-known/openid-configuration`.\ndocs: https://sandscale.dev/docs/api/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/sandscale-dev/authentication/sandscale-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Sandbox
- Compute
- MicroVM
- Cloud
---
