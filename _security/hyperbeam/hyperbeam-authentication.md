---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hyperbeam-openapi-generated.yml
  format: yaml
  label: Hyperbeam Dispatch API
  slug: hyperbeam-dispatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbeam/openapi/_ae-authored/hyperbeam-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Hyperbeam Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hyperbeam declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Hyperbeam
provider_slug: hyperbeam
scheme_count: 3
schemes:
- applies_to: Dispatch API (https://engine.hyperbeam.com/v0)
  description: 'API key sent as a bearer token: "To authenticate, provide your API as a bearer token in the Authorization header." Keys are issued through the dashboard; the docs also say "Please contact us via Discord or email for an API key." The same endpoint serves testing and production.'
  header: Authorization
  in: header
  name: apiKeyBearer
  scheme: bearer
  type: http
- applies_to: Session API (the per-session base_url, which is the embed_url with its query parameters removed)
  description: '"To authenticate, provide the session''s admin token as a bearer token in the Authorization header." The admin_token is returned by POST /vm.'
  docs: https://docs.hyperbeam.com/rest-api/session/session-overview
  header: Authorization
  in: header
  name: sessionAdminToken
  scheme: bearer
  type: http
- applies_to: End users joining a session (the embed URL)
  description: Optional participant access control set at session creation with auth.type "webhook" (Hyperbeam calls your endpoint with a bearer you supply, and your response grants or denies access) or "token".
  docs: https://docs.hyperbeam.com/guides/authenticating-participants
  name: participantAuth
  type: other
slug: hyperbeam-authentication
source_filename: hyperbeam-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.hyperbeam.com/rest-api/dispatch/dispatch-overview\ndocs: https://docs.hyperbeam.com/rest-api/dispatch/dispatch-overview\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: Dispatch API (https://engine.hyperbeam.com/v0)\n  description: 'API key sent as a bearer token: \"To authenticate, provide your API as a bearer token in the Authorization header.\" Keys are issued through the dashboard; the docs also say \"Please contact us via Discord or email for an API key.\" The same endpoint serves testing and production.'\n- name: sessionAdminToken\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: Session API (the per-session base_url, which is the embed_url with its query parameters removed)\n  description: '\"To authenticate, provide the session''s admin token as a bearer token in the Authorization header.\" The admin_token\
  \ is returned by POST /vm.'\n  docs: https://docs.hyperbeam.com/rest-api/session/session-overview\n- name: participantAuth\n  type: other\n  applies_to: End users joining a session (the embed URL)\n  description: 'Optional participant access control set at session creation with auth.type \"webhook\" (Hyperbeam calls your endpoint with a bearer you supply, and your response grants or denies access) or \"token\".'\n  docs: https://docs.hyperbeam.com/guides/authenticating-participants\nguidance: Requests to the Hyperbeam API should not be made from the client, because doing so exposes your API key; make them from a backend (FAQ, https://docs.hyperbeam.com/home/faq).\n"
source_yaml_url: https://artifacts.apis.io/hyperbeam/authentication/hyperbeam-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Virtual Browser
- Cloud Browser
- Co-Browsing
- Embeddings
- Streaming
- Multiplayer
- Developer Tools
---
