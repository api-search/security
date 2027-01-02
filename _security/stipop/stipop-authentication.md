---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stipop-openapi-generated.yml
  format: yaml
  label: Stipop Chat Sticker API
  slug: chat-sticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipop/openapi/_ae-authored/stipop-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Stipop Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stipop declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Stipop
provider_slug: stipop
scheme_count: 2
schemes:
- description: Stipop API Key for your app, issued and managed in the Stipop Dashboard (https://dashboard.stipop.io). Sent as the `apikey` request header on every endpoint page and curl example.
  header: apikey
  in: header
  key_management: https://dashboard.stipop.io
  name: apikey
  type: apiKey
- description: The overview page also states authentication via HTTP Basic Auth with the API key as the username and no password. The endpoint examples use the apikey header instead.
  name: basic-auth-username
  scheme: basic
  type: http
slug: stipop-authentication
source_filename: stipop-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.stipop.io/en/chat/get-started/before-you-begin\ndocs: https://docs.stipop.io/en/chat/get-started/before-you-begin\nname: Stipop authentication\nschemes:\n- name: apikey\n  type: apiKey\n  in: header\n  header: apikey\n  description: Stipop API Key for your app, issued and managed in the Stipop Dashboard (https://dashboard.stipop.io). Sent\n    as the `apikey` request header on every endpoint page and curl example.\n  key_management: https://dashboard.stipop.io\n- name: basic-auth-username\n  type: http\n  scheme: basic\n  description: The overview page also states authentication via HTTP Basic Auth with the API key as the username and no password.\n    The endpoint examples use the apikey header instead.\ntransport: HTTPS only; plain HTTP calls fail and unauthenticated requests fail.\nobserved:\n  url: https://messenger.stipop.io/\n  status: 401\n  body: '{\"status\":\"fail\",\"message\":\"non exist apikey\",\"\
  code\":\"9000\"}'\n"
source_yaml_url: https://artifacts.apis.io/stipop/authentication/stipop-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Stickers
- Messaging
- Chat
- SDK
- Content
- Social Media
---
