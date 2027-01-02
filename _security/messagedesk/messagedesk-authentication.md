---
anonymous_access: false
api_key_in: []
api_specs:
- filename: messagedesk-openapi-generated.yml
  format: yaml
  label: MessageDesk API
  slug: messagedesk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messagedesk/openapi/_ae-authored/messagedesk-openapi-generated.yml
auth_types: []
description: Authentication for MessageDesk Developer API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MessageDesk Authentication
name_suffix: Authentication
oauth_flows: []
overview: MessageDesk declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MessageDesk
provider_slug: messagedesk
scheme_count: 1
schemes:
- evidence: 'The Developer API uses **OAuth 2.0**. Every request carries an access token in the `Authorization` header:'
  header: Authorization
  how_to_obtain: User signs in via the MessageDesk authorization page; the provider exchanges the authorization code for an access token and a refresh token and stores them.
  location: header
  name: OAuth 2.0
  type: http-bearer
slug: messagedesk-authentication
source_filename: messagedesk-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.messagedesk.com/developer/authentication.md
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.messagedesk.com/developer/authentication.md\nsources:\n- https://docs.messagedesk.com/developer/authentication.md\n- https://docs.messagedesk.com/relays/create-edit.md\ndescription: Authentication for MessageDesk Developer API\nschemes:\n- type: http-bearer\n  name: OAuth 2.0\n  evidence: 'The Developer API uses **OAuth 2.0**. Every request carries an access token in the `Authorization` header:'\n  location: header\n  header: Authorization\n  how_to_obtain: User signs in via the MessageDesk authorization page; the provider exchanges the authorization code for an access token and a\n    refresh token and stores them.\ndocs: https://docs.messagedesk.com/developer/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/messagedesk/authentication/messagedesk-authentication.yml
summary_line: 1 scheme
tags:
- Business Texting
- Dispatch
- Compliance
- Integration
- Messaging Inbox
---
