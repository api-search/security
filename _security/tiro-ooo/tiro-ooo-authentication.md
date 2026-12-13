---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tiro-ooo-folder-api-openapi.yml
  format: yaml
  label: Tiro Folder API
  slug: tiro-ooo-folder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-folder-api-openapi.yml
- filename: tiro-ooo-note-api-openapi.yml
  format: yaml
  label: Tiro Note API
  slug: tiro-ooo-note-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-note-api-openapi.yml
- filename: tiro-ooo-note-document-api-openapi.yml
  format: yaml
  label: Tiro Note Document API
  slug: tiro-ooo-note-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-note-document-api-openapi.yml
- filename: tiro-ooo-note-document-template-api-openapi.yml
  format: yaml
  label: Tiro Note Document Template API
  slug: tiro-ooo-note-document-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-note-document-template-api-openapi.yml
- filename: tiro-ooo-note-share-link-api-openapi.yml
  format: yaml
  label: Tiro Note Share Link API
  slug: tiro-ooo-note-share-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-note-share-link-api-openapi.yml
- filename: tiro-ooo-note-summary-api-openapi.yml
  format: yaml
  label: Tiro Note Summary API
  slug: tiro-ooo-note-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-note-summary-api-openapi.yml
- filename: tiro-ooo-organization-api-openapi.yml
  format: yaml
  label: Tiro Organization API
  slug: tiro-ooo-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-organization-api-openapi.yml
- filename: tiro-ooo-realtime-transcription-api-openapi.yml
  format: yaml
  label: Tiro Realtime Transcription API
  slug: tiro-ooo-realtime-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-realtime-transcription-api-openapi.yml
- filename: tiro-ooo-voice-file-api-openapi.yml
  format: yaml
  label: Tiro Voice File API
  slug: tiro-ooo-voice-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-voice-file-api-openapi.yml
- filename: tiro-ooo-wiki-api-openapi.yml
  format: yaml
  label: Tiro Wiki API
  slug: tiro-ooo-wiki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-wiki-api-openapi.yml
- filename: tiro-ooo-word-memory-api-openapi.yml
  format: yaml
  label: Tiro Word Memory API
  slug: tiro-ooo-word-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-word-memory-api-openapi.yml
- filename: tiro-ooo-workspace-api-openapi.yml
  format: yaml
  label: Tiro Workspace API
  slug: tiro-ooo-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiro-ooo/openapi/tiro-ooo-workspace-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tiro Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tiro declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Tiro
provider_slug: tiro-ooo
scheme_count: 2
schemes:
- evidence: 'The Tiro API authenticates with an API key or an OAuth access token. Either way, you send it in the Authorization: Bearer <value> header of every request.'
  header: Authorization
  location: header
  name: API key
  type: http-bearer
- authorize_url: https://api.tiro.ooo/v1/oauth/authorize
  evidence: OAuth apps support only the Authorization Code flow with PKCE.
  flows:
  - authorization_code
  name: OAuth app
  scopes:
  - note:read
  - note:write
  - note_summary:read
  - note_summary:write
  - note_document:read
  - note_document:write
  - note_document_template:read
  - folder:read
  - folder:write
  - wiki:read
  - word_memory:read
  type: oauth2
slug: tiro-ooo-authentication
source_filename: tiro-ooo-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.tiro.ooo/en/enterprise/keys-and-connections.md
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.tiro.ooo/en/enterprise/keys-and-connections.md\nsources:\n- https://docs.tiro.ooo/en/enterprise/keys-and-connections.md\n- https://docs.tiro.ooo/en/developers/fundamentals/choose-auth\n- https://docs.tiro.ooo/en/developers/fundamentals/authentication\n- https://docs.tiro.ooo/en/developers/fundamentals/oauth\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: 'The Tiro API authenticates with an API key or an OAuth access token. Either way, you send it in the Authorization: Bearer <value>\n    header of every request.'\n  location: header\n  header: Authorization\n- type: oauth2\n  name: OAuth app\n  evidence: OAuth apps support only the Authorization Code flow with PKCE.\n  flows:\n  - authorization_code\n  authorize_url: https://api.tiro.ooo/v1/oauth/authorize\n  scopes:\n  - note:read\n  - note:write\n  - note_summary:read\n  - note_summary:write\n  - note_document:read\n\
  \  - note_document:write\n  - note_document_template:read\n  - folder:read\n  - folder:write\n  - wiki:read\n  - word_memory:read\ndocs: https://docs.tiro.ooo/en/enterprise/keys-and-connections.md\n"
source_yaml_url: https://artifacts.apis.io/tiro-ooo/authentication/tiro-ooo-authentication.yml
summary_line: 2 schemes
tags:
- AI Meeting Notes
- Transcription
- Translation
- Enterprise Security
- Document Automation
---
