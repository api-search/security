---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Oki Authentication
name_suffix: Authentication
oauth_flows: []
overview: Oki declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Oki
provider_slug: oki
scheme_count: 2
schemes:
- description: The agent opens your Home's sign-in page, the owner approves it once, and it gets a token for that Home only.
  name: OAuth sign-in
  quote: 'Sign-in is OAuth: the agent opens your Home''s sign-in page, you approve it once, and it gets a token for your Home only. No keys to copy. Claude Code '
  type: oauth2
- description: Created in Oki Settings > Use Oki from other assistants; shown once; reach is read, read and add, or read, add and delete; Disconnect ends it.
  env_vars:
  - OKI_TOKEN
  - OKI_URL
  header: 'Authorization: Bearer <token>'
  name: Access token
  scheme: bearer
  type: http
slug: oki-authentication
source_filename: oki-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://okihome.ai/developers\ndocs: https://okihome.ai/developers\nschemes:\n- name: OAuth sign-in\n  type: oauth2\n  description: The agent opens your Home's sign-in page, the owner approves it once, and it gets a token for that Home only.\n  quote: 'Sign-in is OAuth: the agent opens your Home''s sign-in page, you approve it once, and it gets a token for your Home\n    only. No keys to copy. Claude Code '\n- name: Access token\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <token>'\n  description: Created in Oki Settings > Use Oki from other assistants; shown once; reach is read, read and add, or read,\n    add and delete; Disconnect ends it.\n  env_vars:\n  - OKI_TOKEN\n  - OKI_URL\nnote: Token reach levels are product settings, not published OAuth scope strings, so no scopes artifact was written.\n"
source_yaml_url: https://artifacts.apis.io/oki/authentication/oki-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Personal AI
- MCP
- Personal Data
- File Storage
- Local AI
- Hardware
- Privacy
---
