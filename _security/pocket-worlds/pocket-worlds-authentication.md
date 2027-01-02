---
anonymous_access: true
api_key_in: []
api_specs:
- filename: pocket-worlds-conversations-api-openapi.yml
  format: yaml
  label: Pocket Worlds Conversations API
  slug: pocket-worlds-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-conversations-api-openapi.yml
- filename: pocket-worlds-grabs-api-openapi.yml
  format: yaml
  label: Pocket Worlds Grabs API
  slug: pocket-worlds-grabs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-grabs-api-openapi.yml
- filename: pocket-worlds-items-api-openapi.yml
  format: yaml
  label: Pocket Worlds Items API
  slug: pocket-worlds-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-items-api-openapi.yml
- filename: pocket-worlds-posts-api-openapi.yml
  format: yaml
  label: Pocket Worlds Posts API
  slug: pocket-worlds-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-posts-api-openapi.yml
- filename: pocket-worlds-rooms-api-openapi.yml
  format: yaml
  label: Pocket Worlds Rooms API
  slug: pocket-worlds-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-rooms-api-openapi.yml
- filename: pocket-worlds-users-api-openapi.yml
  format: yaml
  label: Pocket Worlds Users API
  slug: pocket-worlds-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-users-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pocket Worlds Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pocket Worlds declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Pocket Worlds
provider_slug: pocket-worlds
scheme_count: 2
schemes:
- api: Highrise Public Web API
  description: '"As of now, the API does not mandate any authentication tokens or API keys. All accessible data is public." The provider spec declares no securitySchemes.'
  name: none
  type: none
- api: Highrise Bot API
  description: Bots authenticate with a bot API token generated in the Highrise Create Portal (Dashboard > Bots & API Keys > generate API Token), used when connecting the bot.
  docs: https://create.highrise.game/learn/guides/bots/creating-a-bot
  name: bot-api-token
  type: apiKey
slug: pocket-worlds-authentication
source_filename: pocket-worlds-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://create.highrise.game/learn/web-api/general/overview\ndocs: https://create.highrise.game/learn/web-api/general/overview\nschemes:\n- name: none\n  type: none\n  api: Highrise Public Web API\n  description: '\"As of now, the API does not mandate any authentication tokens or API keys. All accessible data is public.\" The provider spec declares no securitySchemes.'\n- name: bot-api-token\n  type: apiKey\n  api: Highrise Bot API\n  description: Bots authenticate with a bot API token generated in the Highrise Create Portal (Dashboard > Bots & API Keys > generate API Token), used when connecting the bot.\n  docs: https://create.highrise.game/learn/guides/bots/creating-a-bot\n"
source_yaml_url: https://artifacts.apis.io/pocket-worlds/authentication/pocket-worlds-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Gaming
- Virtual Worlds
- Social
- Avatars
- Metaverse
- Creator Economy
- Bots
---
