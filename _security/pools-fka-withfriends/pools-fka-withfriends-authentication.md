---
anonymous_access: true
api_key_in: []
api_specs:
- filename: pools-fka-withfriends-openapi-generated.yml
  format: yaml
  label: Pools Public Events API
  slug: pools-public-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pools-fka-withfriends/openapi/_ae-authored/pools-fka-withfriends-openapi-generated.yml
- filename: pools-fka-withfriends-openapi-generated.yml
  format: yaml
  label: Pools Organization Events API
  slug: pools-organization-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pools-fka-withfriends/openapi/_ae-authored/pools-fka-withfriends-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pools Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pools declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Pools
provider_slug: pools-fka-withfriends
scheme_count: 3
schemes:
- applies_to:
  - https://pools.events/api/public-events/v1/
  - https://pools.events/mcp/public/
  name: none (public)
  type: none
- header: 'Authorization: Bearer <key>'
  in: header
  key_types:
  - account key (your activity, your organizations and pools)
  - community pool key (one calendar)
  - organization key (one team)
  name: bearerKey
  quote: 'Store the key from Copy for AI privately. Send it in the Authorization: Bearer <key> header.'
  scheme: bearer
  type: http
- authorization_endpoint: https://pools.events/chatgpt/oauth/authorize/
  client_id_metadata_document_supported: true
  name: oauth2
  note: Account sign-in requires a registered client (per https://pools.events/ai/).
  registered_clients:
  - pools-claude
  - pools-openai
  token_endpoint: https://pools.events/chatgpt/oauth/token/
  type: oauth2
slug: pools-fka-withfriends-authentication
source_filename: pools-fka-withfriends-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://pools.events/features/event-api/\n- https://pools.events/ai/\n- https://pools.events/.well-known/oauth-authorization-server\ndocs: https://pools.events/features/event-api/\nsummary: Public event search needs no key. Private access uses a bearer key (account, organization or community pool key,\n  issued in the Pools UI via Copy for AI) in the Authorization header, or OAuth 2.0 sign-in for registered MCP clients.\nschemes:\n- name: none (public)\n  type: none\n  applies_to:\n  - https://pools.events/api/public-events/v1/\n  - https://pools.events/mcp/public/\n- name: bearerKey\n  type: http\n  scheme: bearer\n  in: header\n  header: 'Authorization: Bearer <key>'\n  key_types:\n  - account key (your activity, your organizations and pools)\n  - community pool key (one calendar)\n  - organization key (one team)\n  quote: 'Store the key from Copy for AI privately. Send it in the Authorization: Bearer <key> header.'\n\
  - name: oauth2\n  type: oauth2\n  authorization_endpoint: https://pools.events/chatgpt/oauth/authorize/\n  token_endpoint: https://pools.events/chatgpt/oauth/token/\n  client_id_metadata_document_supported: true\n  registered_clients:\n  - pools-claude\n  - pools-openai\n  note: Account sign-in requires a registered client (per https://pools.events/ai/).\n"
source_yaml_url: https://artifacts.apis.io/pools-fka-withfriends/authentication/pools-fka-withfriends-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Event
- Ticketing
- Membership
- Community
- MCP
- Non-Profit
- Arts
---
