---
anonymous_access: false
api_key_in: []
api_specs:
- filename: talkjs-conversations-api-openapi.yml
  format: yaml
  label: TalkJS Conversations API
  slug: talkjs-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-conversations-api-openapi.yml
- filename: talkjs-import-api-openapi.yml
  format: yaml
  label: TalkJS Import API
  slug: talkjs-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-import-api-openapi.yml
- filename: talkjs-messages-api-openapi.yml
  format: yaml
  label: TalkJS Messages API
  slug: talkjs-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-messages-api-openapi.yml
- filename: talkjs-participants-api-openapi.yml
  format: yaml
  label: TalkJS Participants API
  slug: talkjs-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-participants-api-openapi.yml
- filename: talkjs-users-api-openapi.yml
  format: yaml
  label: TalkJS Users API
  slug: talkjs-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-users-api-openapi.yml
- filename: talkjs-app-metadata-api-openapi.yml
  format: yaml
  label: TalkJS App metadata API
  slug: talkjs-app-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-app-metadata-api-openapi.yml
- filename: talkjs-batch-operations-api-openapi.yml
  format: yaml
  label: TalkJS Batch operations API
  slug: talkjs-batch-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-batch-operations-api-openapi.yml
- filename: talkjs-files-api-openapi.yml
  format: yaml
  label: TalkJS Files API
  slug: talkjs-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-files-api-openapi.yml
- filename: talkjs-notifications-api-openapi.yml
  format: yaml
  label: TalkJS Notifications API
  slug: talkjs-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-notifications-api-openapi.yml
- filename: talkjs-participation-api-openapi.yml
  format: yaml
  label: TalkJS Participation API
  slug: talkjs-participation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-participation-api-openapi.yml
- filename: talkjs-user-presence-api-openapi.yml
  format: yaml
  label: TalkJS User presence API
  slug: talkjs-user-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-user-presence-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TalkJS Authentication
name_suffix: Authentication
oauth_flows: []
overview: TalkJS secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TalkJS
provider_slug: talkjs
scheme_count: 1
schemes:
- description: 'A TalkJS secret key or a short-lived JWT with admin claims, sent as "Authorization: Bearer <token>".'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/talkjs-openapi.yml
  type: http
slug: talkjs-authentication
source_filename: talkjs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/talkjs-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'A TalkJS secret key or a short-lived JWT with admin claims, sent as \"Authorization:\n    Bearer <token>\".'\n  sources:\n  - openapi/talkjs-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/talkjs/authentication/talkjs-authentication.yml
summary_line: http · 1 scheme
tags:
- Chat
- Messaging
- Communications
- SDK
- Webhook
---
