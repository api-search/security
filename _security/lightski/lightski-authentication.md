---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Lightski Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lightski declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Lightski
provider_slug: lightski
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Server-side HS256 JWT signed with the Lightski client secret (kept in an env var such as LIGHTSKI_CLIENT_SECRET), claims iss = Lightski Client ID and userId = your user's id; passed to LightskiEmbedder as userJwt together with clientId and an embedToken. Client ID comes from app.lightski.com/settings/embed and embed tokens from app.lightski.com/embeds (per the README; not fetched).
  name: embed-user-jwt
  scheme: bearer
  scope: embed SDK (@lightski/react), legacy embedded-analytics product
  type: http
slug: lightski-authentication
source_filename: lightski-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://registry.npmjs.org/@lightski/react\ndocs: https://www.npmjs.com/package/@lightski/react\nsummary: No public REST API or OpenAPI is published. The only documented auth is for the legacy embed SDK, where the\n  customer's server signs a user JWT with its Lightski client secret and passes it to the LightskiEmbedder component.\nschemes:\n- name: embed-user-jwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'Server-side HS256 JWT signed with the Lightski client secret (kept in an env var such as LIGHTSKI_CLIENT_SECRET),\n    claims iss = Lightski Client ID and userId = your user''s id; passed to LightskiEmbedder as userJwt together with\n    clientId and an embedToken. Client ID comes from app.lightski.com/settings/embed and embed tokens from app.lightski.com/embeds\n    (per the README; not fetched).'\n  scope: embed SDK (@lightski/react), legacy embedded-analytics product\n"
source_yaml_url: https://artifacts.apis.io/lightski/authentication/lightski-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Automation
- Enterprise
- Computer Use
- Y Combinator
---
