---
anonymous_access: false
api_key_in: []
api_specs:
- filename: unotes-net-free-tools-api-openapi.yml
  format: yaml
  label: uNotes Free tools API
  slug: unotes-net-free-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unotes-net/openapi/unotes-net-free-tools-api-openapi.yml
auth_types: []
description: uNotes supports OAuth 2.1 (default) with browser‑based sign‑in and PKCE, and an optional API key that can be sent as a Bearer token.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: uNotes Authentication
name_suffix: Authentication
oauth_flows: []
overview: uNotes declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: uNotes
provider_slug: unotes-net
scheme_count: 2
schemes:
- evidence: OAuth 2.1 (default) opens a browser sign-in and consent screen the first time a tool is called.
  flows:
  - authorization_code
  how_to_obtain: The first tool call opens the user's browser to sign in to uNotes and approve the listed scopes on a consent screen.
  name: OAuth 2.1
  scopes:
  - documents:read
  - search:read
  - library:read
  - quizzes:read
  - flashcards:read
  - study:read
  - profile:read
  - study:write
  - library:write
  - lecture:write
  - chat
  - content:delete
  - billing:manage
  - account:manage
  - connections:manage
  - support:write
  - keys:manage
  type: oauth2
- evidence: the user can create an API key in Settings, Developers, API keys and send it as a Bearer token; the key holds only the permission groups chosen at creation.
  header: Authorization
  how_to_obtain: Create an API key in Settings → Developers → API keys and use its value as a Bearer token in the Authorization header.
  location: header
  name: API key
  type: http-bearer
slug: unotes-net-authentication
source_filename: unotes-net-authentication.yml
source_heading: Authentication Profile
source_url: https://unotes.net/docs/getting-started
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://unotes.net/docs/getting-started\nsources:\n- https://unotes.net/docs/getting-started\n- https://unotes.net/agent-setup/prompt.md\n- https://unotes.net/agent-setup\n- https://unotes.net/docs/getting-started.md\ndescription: uNotes supports OAuth 2.1 (default) with browser‑based sign‑in and PKCE, and an optional API key that can be sent as a Bearer token.\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: OAuth 2.1 (default) opens a browser sign-in and consent screen the first time a tool is called.\n  flows:\n  - authorization_code\n  scopes:\n  - documents:read\n  - search:read\n  - library:read\n  - quizzes:read\n  - flashcards:read\n  - study:read\n  - profile:read\n  - study:write\n  - library:write\n  - lecture:write\n  - chat\n  - content:delete\n  - billing:manage\n  - account:manage\n  - connections:manage\n  - support:write\n  - keys:manage\n  how_to_obtain:\
  \ The first tool call opens the user's browser to sign in to uNotes and approve the listed scopes on a consent screen.\n- type: http-bearer\n  name: API key\n  evidence: the user can create an API key in Settings, Developers, API keys and send it as a Bearer token; the key holds only the permission\n    groups chosen at creation.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Settings → Developers → API keys and use its value as a Bearer token in the Authorization header.\ndocs: https://unotes.net/docs/getting-started\n"
source_yaml_url: https://artifacts.apis.io/unotes-net/authentication/unotes-net-authentication.yml
summary_line: 2 schemes
tags:
- Education
- Student Platform
- Artificial Intelligence
- Notes
- Community
---
