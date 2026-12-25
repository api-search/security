---
anonymous_access: false
api_key_in: []
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Letterbook Authentication
name_suffix: Authentication
oauth_flows: []
overview: Letterbook secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Letterbook
provider_slug: letterbook
scheme_count: 1
schemes:
- description: 'Server-side API key created in Letterbook and sent as "Authorization: Bearer LETTERBOOK_API_KEY". The docs say keys must only live in trusted server-side environments (backend services, serverless functions, secure job workers, secret managers) and never in browser JavaScript, mobile apps, public repositories or client-exposed environment variables.'
  example: 'curl https://api.letterbook.ai/api/example -H "Authorization: Bearer LETTERBOOK_API_KEY"'
  header: Authorization
  in: header
  key_management:
    creation: Create an API key in Letterbook (in-app).
    revocation: Revoke keys immediately if they are exposed.
    rotation: Rotate keys on a regular schedule, when teammates leave, when infrastructure changes, or when a key may have been exposed; keep old and new keys separate during rollout.
  name: bearerApiKey
  scheme: bearer
  sources:
  - https://www.letterbook.ai/docs/api/authentication
  type: http
slug: letterbook-authentication
source_filename: letterbook-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://www.letterbook.ai/docs/api/authentication\ndocs: https://www.letterbook.ai/docs/api/authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: 'Server-side API key created in Letterbook and sent as \"Authorization: Bearer LETTERBOOK_API_KEY\".\n    The docs say keys must only live in trusted server-side environments (backend services, serverless functions,\n    secure job workers, secret managers) and never in browser JavaScript, mobile apps, public repositories or client-exposed\n    environment variables.'\n  example: 'curl https://api.letterbook.ai/api/example -H \"Authorization: Bearer LETTERBOOK_API_KEY\"'\n  key_management:\n    creation: Create an API key in Letterbook (in-app).\n    rotation: Rotate keys on a regular schedule, when teammates leave, when infrastructure changes, or when a key may\n      have\
  \ been exposed; keep old and new keys separate during rollout.\n    revocation: Revoke keys immediately if they are exposed.\n  sources:\n  - https://www.letterbook.ai/docs/api/authentication\noauth2: false\nnote: No OpenAPI is published; the profile is read from the docs page. No OAuth, scopes or test/live key distinction\n  is documented.\n"
source_yaml_url: https://artifacts.apis.io/letterbook/authentication/letterbook-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Customer Support
- Help Desk
- Artificial Intelligence
- Ticketing
- Help Center
- Automation
- Y Combinator
---
