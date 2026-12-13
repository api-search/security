---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: arena-actions-api-openapi.yml
  format: yaml
  label: Arena Actions API
  slug: arena-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-actions-api-openapi.yml
- filename: arena-analytics-api-openapi.yml
  format: yaml
  label: Arena Analytics API
  slug: arena-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-analytics-api-openapi.yml
- filename: arena-authentication-api-openapi.yml
  format: yaml
  label: Arena Authentication API
  slug: arena-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-authentication-api-openapi.yml
- filename: arena-bans-api-openapi.yml
  format: yaml
  label: Arena Bans API
  slug: arena-bans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-bans-api-openapi.yml
- filename: arena-blogs-api-openapi.yml
  format: yaml
  label: Arena Blogs API
  slug: arena-blogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-blogs-api-openapi.yml
- filename: arena-channels-api-openapi.yml
  format: yaml
  label: Arena Channels API
  slug: arena-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-channels-api-openapi.yml
- filename: arena-chats-api-openapi.yml
  format: yaml
  label: Arena Chats API
  slug: arena-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-chats-api-openapi.yml
- filename: arena-commerce-ais-api-openapi.yml
  format: yaml
  label: Arena Commerce Ais API
  slug: arena-commerce-ais-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-commerce-ais-api-openapi.yml
- filename: arena-content-manager-api-openapi.yml
  format: yaml
  label: Arena Content Manager API
  slug: arena-content-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-content-manager-api-openapi.yml
- filename: arena-dashboard-users-api-openapi.yml
  format: yaml
  label: Arena Dashboard Users API
  slug: arena-dashboard-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-dashboard-users-api-openapi.yml
- filename: arena-message-reports-api-openapi.yml
  format: yaml
  label: Arena Message Reports API
  slug: arena-message-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-message-reports-api-openapi.yml
- filename: arena-messages-api-openapi.yml
  format: yaml
  label: Arena Messages API
  slug: arena-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-messages-api-openapi.yml
- filename: arena-moderators-api-openapi.yml
  format: yaml
  label: Arena Moderators API
  slug: arena-moderators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-moderators-api-openapi.yml
- filename: arena-organizations-api-openapi.yml
  format: yaml
  label: Arena Organizations API
  slug: arena-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-organizations-api-openapi.yml
- filename: arena-poll-api-openapi.yml
  format: yaml
  label: Arena Poll API
  slug: arena-poll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-poll-api-openapi.yml
- filename: arena-posts-api-openapi.yml
  format: yaml
  label: Arena Posts API
  slug: arena-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-posts-api-openapi.yml
- filename: arena-profanities-api-openapi.yml
  format: yaml
  label: Arena Profanities API
  slug: arena-profanities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-profanities-api-openapi.yml
- filename: arena-public-api-openapi.yml
  format: yaml
  label: Arena Public API
  slug: arena-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-public-api-openapi.yml
- filename: arena-sites-api-openapi.yml
  format: yaml
  label: Arena Sites API
  slug: arena-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-sites-api-openapi.yml
- filename: arena-sports-api-openapi.yml
  format: yaml
  label: Arena Sports API
  slug: arena-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-sports-api-openapi.yml
- filename: arena-stream-templates-api-openapi.yml
  format: yaml
  label: Arena Stream Templates API
  slug: arena-stream-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-stream-templates-api-openapi.yml
- filename: arena-tags-api-openapi.yml
  format: yaml
  label: Arena Tags API
  slug: arena-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-tags-api-openapi.yml
- filename: arena-users-api-openapi.yml
  format: yaml
  label: Arena Users API
  slug: arena-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-users-api-openapi.yml
auth_types:
- apiKey
- http
description: 'Arena''s Platform API and SDKs authenticate over an Authorization header using one of two credential types: a site API Key, or a JSON Web Token (JWT). JWT is also the mechanism for Single Sign-On (SSO) so a host site can pass an already authenticated end user into Live Chat and Live Blog. There is no OpenAPI document published for Arena, so this profile is captured from the developer docs rather than derived from a spec.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Arena Authentication
name_suffix: Authentication
oauth_flows: []
overview: Arena secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Arena
provider_slug: arena
scheme_count: 2
schemes:
- description: Site API key sent in the Authorization header. The site slug and keys are obtained from the Arena Dashboard (dashboard.arena.im) or the Platform API.
  header: Authorization
  in: header
  name: apiKey
  sources:
  - https://developers.arena.im/
  type: apiKey
- bearerFormat: JWT
  description: JSON Web Token sent in the Authorization header. Also used to implement Single Sign-On (SSO) for Live Chat and Live Blog, passing a host site's authenticated user identity into Arena.
  name: jwt
  scheme: bearer
  sources:
  - https://help.arena.im/en/articles/5211494-documentation-for-developers
  type: http
slug: arena-authentication
source_filename: arena-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-18'\nmethod: searched\nsource: https://developers.arena.im/ + https://help.arena.im/en/articles/5211494-documentation-for-developers\ndocs: https://developers.arena.im/\ndescription: >-\n  Arena's Platform API and SDKs authenticate over an Authorization header using\n  one of two credential types: a site API Key, or a JSON Web Token (JWT). JWT is\n  also the mechanism for Single Sign-On (SSO) so a host site can pass an already\n  authenticated end user into Live Chat and Live Blog. There is no OpenAPI\n  document published for Arena, so this profile is captured from the developer\n  docs rather than derived from a spec.\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n  - name: apiKey\n    type: apiKey\n    in: header\n    header: Authorization\n    description: >-\n      Site API key sent in the Authorization header. The site slug and keys are\n      obtained from the Arena Dashboard (dashboard.arena.im) or the Platform API.\n\
  \    sources:\n    - https://developers.arena.im/\n  - name: jwt\n    type: http\n    scheme: bearer\n    bearerFormat: JWT\n    description: >-\n      JSON Web Token sent in the Authorization header. Also used to implement\n      Single Sign-On (SSO) for Live Chat and Live Blog, passing a host site's\n      authenticated user identity into Arena.\n    sources:\n    - https://help.arena.im/en/articles/5211494-documentation-for-developers\nsso:\n  supported: true\n  mechanism: JWT\n  applies_to:\n  - Live Chat\n  - Live Blog\n"
source_yaml_url: https://artifacts.apis.io/arena/authentication/arena-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Developer Tools
- Audience Engagement
- Live Chat
- Live Blog
- Comments
- Community
- Real-Time
- Moderation
- Media
---
