---
anonymous_access: false
api_key_in: []
api_specs:
- filename: turink-com-account-api-key-controller-api-openapi.yml
  format: yaml
  label: Turink Account API Key Controller API
  slug: turink-com-account-api-key-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-account-api-key-controller-api-openapi.yml
- filename: turink-com-account-note-color-controller-api-openapi.yml
  format: yaml
  label: Turink Account Note Color Controller API
  slug: turink-com-account-note-color-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-account-note-color-controller-api-openapi.yml
- filename: turink-com-account-storage-controller-api-openapi.yml
  format: yaml
  label: Turink Account Storage Controller API
  slug: turink-com-account-storage-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-account-storage-controller-api-openapi.yml
- filename: turink-com-auth-controller-api-openapi.yml
  format: yaml
  label: Turink Auth Controller API
  slug: turink-com-auth-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-auth-controller-api-openapi.yml
- filename: turink-com-document-controller-api-openapi.yml
  format: yaml
  label: Turink Document Controller API
  slug: turink-com-document-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-document-controller-api-openapi.yml
- filename: turink-com-document-edit-controller-api-openapi.yml
  format: yaml
  label: Turink Document Edit Controller API
  slug: turink-com-document-edit-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-document-edit-controller-api-openapi.yml
- filename: turink-com-document-note-controller-api-openapi.yml
  format: yaml
  label: Turink Document Note Controller API
  slug: turink-com-document-note-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-document-note-controller-api-openapi.yml
- filename: turink-com-group-controller-api-openapi.yml
  format: yaml
  label: Turink Group Controller API
  slug: turink-com-group-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-group-controller-api-openapi.yml
- filename: turink-com-image-controller-api-openapi.yml
  format: yaml
  label: Turink Image Controller API
  slug: turink-com-image-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-image-controller-api-openapi.yml
- filename: turink-com-my-note-controller-api-openapi.yml
  format: yaml
  label: Turink My Note Controller API
  slug: turink-com-my-note-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-my-note-controller-api-openapi.yml
- filename: turink-com-public-docs-controller-api-openapi.yml
  format: yaml
  label: Turink Public Docs Controller API
  slug: turink-com-public-docs-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-public-docs-controller-api-openapi.yml
- filename: turink-com-share-meta-controller-api-openapi.yml
  format: yaml
  label: Turink Share Meta Controller API
  slug: turink-com-share-meta-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-share-meta-controller-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Turink Authentication
name_suffix: Authentication
oauth_flows: []
overview: Turink secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Turink
provider_slug: turink-com
scheme_count: 1
schemes:
- description: 'API key issued from the web app. The value starts with `pmk_` and is shown once at creation.


    Scopes are independent: `documents:write` does not grant `documents:read`.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/postmd-turink-com-openapi.json
  type: http
slug: turink-com-authentication
source_filename: turink-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/postmd-turink-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: |-\n    API key issued from the web app. The value starts with `pmk_` and is shown once at creation.\n\n    Scopes are independent: `documents:write` does not grant `documents:read`.\n  sources:\n  - openapi/postmd-turink-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/turink-com/authentication/turink-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Agentic Engineering
- AI Agents
- macOS Utilities
- Research Publications
- Markdown Sharing
- Transcription
---
