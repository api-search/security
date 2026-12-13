---
anonymous_access: false
api_key_in: []
api_specs:
- filename: taskdeck-me-openapi-generated.yml
  format: yaml
  label: TaskDeck API
  slug: taskdeck-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskdeck-me/openapi/_ae-authored/taskdeck-me-openapi-generated.yml
auth_types: []
description: TaskDeck uses OAuth 2.1 sign‑in with the authorization code flow (PKCE) and dynamic client registration.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TaskDeck Authentication
name_suffix: Authentication
oauth_flows: []
overview: TaskDeck declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TaskDeck
provider_slug: taskdeck-me
scheme_count: 1
schemes:
- evidence: OAuth 2.1 sign-in Authorization code with PKCE, dynamic client registration and Client ID Metadata Documents.
  flows:
  - authorization_code
  how_to_obtain: Clients register dynamically and obtain a client ID, then perform the OAuth 2.1 authorization code flow with PKCE to receive an access token.
  name: OAuth 2.1
  type: oauth2
slug: taskdeck-me-authentication
source_filename: taskdeck-me-authentication.yml
source_heading: Authentication Profile
source_url: https://taskdeck.me/api-docs
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://taskdeck.me/api-docs\nsources:\n- https://taskdeck.me/api-docs\n- https://taskdeck.me/guides\ndescription: TaskDeck uses OAuth 2.1 sign‑in with the authorization code flow (PKCE) and dynamic client registration.\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: OAuth 2.1 sign-in Authorization code with PKCE, dynamic client registration and Client ID Metadata Documents.\n  flows:\n  - authorization_code\n  how_to_obtain: Clients register dynamically and obtain a client ID, then perform the OAuth 2.1 authorization code flow with PKCE to receive\n    an access token.\ndocs: https://taskdeck.me/api-docs\n"
source_yaml_url: https://artifacts.apis.io/taskdeck-me/authentication/taskdeck-me-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Task Management
- Collaboration
- Automation
- Small Teams
---
