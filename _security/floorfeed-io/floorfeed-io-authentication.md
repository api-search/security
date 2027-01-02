---
anonymous_access: false
api_key_in: []
api_specs:
- filename: floorfeed-io-badges-api-openapi.yml
  format: yaml
  label: FloorFeed Badges API
  slug: floorfeed-io-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/floorfeed-io/openapi/floorfeed-io-badges-api-openapi.yml
- filename: floorfeed-io-moments-api-openapi.yml
  format: yaml
  label: FloorFeed Moments API
  slug: floorfeed-io-moments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/floorfeed-io/openapi/floorfeed-io-moments-api-openapi.yml
- filename: floorfeed-io-soulbound-api-openapi.yml
  format: yaml
  label: FloorFeed Soulbound API
  slug: floorfeed-io-soulbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/floorfeed-io/openapi/floorfeed-io-soulbound-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FloorFeed Authentication
name_suffix: Authentication
oauth_flows: []
overview: FloorFeed secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: FloorFeed
provider_slug: floorfeed-io
scheme_count: 2
schemes:
- description: An API key from FloorFeed → Settings → Developers (ffsk_…).
  docs_text: 'Server key (ffsk_…): floorfeed.io → Settings → Developers → Create API key. Shown once. Server only: the API refuses one sent from a web page.'
  key_prefix: ffsk_
  name: apiKey
  scheme: bearer
  sources:
  - openapi/floorfeed-io-openapi.yml
  - https://badges.floorfeed.io/docs/integrations
  type: http
- description: 'A game''s publishable key (ffpk_…): POST /v1/badges/award for client-awardable badges only.'
  docs_text: A publishable key (ffpk_…, Dashboard → Keys) is safe to ship in a game build. It can only award badges you marked client-awardable, one player at a time by playerId, once each. It can’t read anything.
  key_prefix: ffpk_
  name: publishableKey
  scheme: bearer
  sources:
  - openapi/floorfeed-io-openapi.yml
  - https://badges.floorfeed.io/docs/client-keys
  type: http
slug: floorfeed-io-authentication
source_filename: floorfeed-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://badges.floorfeed.io/docs/integrations\ndocs: https://badges.floorfeed.io/docs/integrations\ndocs_also:\n- https://badges.floorfeed.io/docs/client-keys\n- https://badges.floorfeed.io/docs/quickstart\n- https://badges.floorfeed.io/docs/mcp\nsummary:\n  types:\n  - http\n  header: 'Authorization: Bearer <key>'\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  key_prefix: ffsk_\n  description: An API key from FloorFeed → Settings → Developers (ffsk_…).\n  docs_text: 'Server key (ffsk_…): floorfeed.io → Settings → Developers → Create API key. Shown once. Server only: the API refuses one sent from a web page.'\n  sources:\n  - openapi/floorfeed-io-openapi.yml\n  - https://badges.floorfeed.io/docs/integrations\n- name: publishableKey\n  type: http\n  scheme: bearer\n  key_prefix: ffpk_\n  description: \"A game's publishable key (ffpk_…): POST /v1/badges/award for client-awardable badges only.\"\n  docs_text: 'A\
  \ publishable key (ffpk_…, Dashboard → Keys) is safe to ship in a game build. It can only award badges you marked client-awardable, one player at a time by playerId, once each. It can’t read anything.'\n  sources:\n  - openapi/floorfeed-io-openapi.yml\n  - https://badges.floorfeed.io/docs/client-keys\nunauthenticated:\n  docs_text: 'No key at all: verify, trophy cases, badge pages, Moments, plans and the OpenAPI document are public.'\nmcp_connector:\n  endpoint: https://floorfeed.io/api/mcp\n  docs_text: 'AI connector: your AI app signs in with your FloorFeed account (you pick what it may see), or you make a personal link in Settings → AI and keep it private.'\n  note: 'The MCP connector is described as OAuth sign-in in badges.floorfeed.io/llms.txt (\"Connector: https://floorfeed.io/api/mcp (OAuth)\"); it is not a scheme of the REST OpenAPI.'\n"
source_yaml_url: https://artifacts.apis.io/floorfeed-io/authentication/floorfeed-io-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- NFT
- Blockchain
- Web3
- Marketplace
- Achievements
- MCP
- Cryptocurrency
---
