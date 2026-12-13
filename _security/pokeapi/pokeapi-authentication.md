---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pokeapi-berries-api-openapi.yml
  format: yaml
  label: PokéAPI Berries API
  slug: pokeapi-berries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-berries-api-openapi.yml
- filename: pokeapi-contests-api-openapi.yml
  format: yaml
  label: PokéAPI Contests API
  slug: pokeapi-contests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-contests-api-openapi.yml
- filename: pokeapi-encounters-api-openapi.yml
  format: yaml
  label: PokéAPI Encounters API
  slug: pokeapi-encounters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-encounters-api-openapi.yml
- filename: pokeapi-evolution-api-openapi.yml
  format: yaml
  label: PokéAPI Evolution API
  slug: pokeapi-evolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-evolution-api-openapi.yml
- filename: pokeapi-games-api-openapi.yml
  format: yaml
  label: PokéAPI Games API
  slug: pokeapi-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-games-api-openapi.yml
- filename: pokeapi-items-api-openapi.yml
  format: yaml
  label: PokéAPI Items API
  slug: pokeapi-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-items-api-openapi.yml
- filename: pokeapi-locations-api-openapi.yml
  format: yaml
  label: PokéAPI Locations API
  slug: pokeapi-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-locations-api-openapi.yml
- filename: pokeapi-machines-api-openapi.yml
  format: yaml
  label: PokéAPI Machines API
  slug: pokeapi-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-machines-api-openapi.yml
- filename: pokeapi-moves-api-openapi.yml
  format: yaml
  label: PokéAPI Moves API
  slug: pokeapi-moves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-moves-api-openapi.yml
- filename: pokeapi-utility-api-openapi.yml
  format: yaml
  label: PokéAPI Utility API
  slug: pokeapi-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-utility-api-openapi.yml
- filename: pokeapi-pokemon-api-openapi.yml
  format: yaml
  label: PokéAPI Pokémon API
  slug: pokeapi-pokemon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-pokemon-api-openapi.yml
- filename: pokeapi-pok-mon-api-openapi.yml
  format: yaml
  label: PokéAPI Pokémon API
  slug: pokeapi-pok-mon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-pok-mon-api-openapi.yml
auth_types: []
description: OpenCollective authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PokéAPI Authentication
name_suffix: Authentication
oauth_flows: []
overview: PokéAPI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PokéAPI
provider_slug: pokeapi
scheme_count: 1
schemes:
- authorize_url: https://opencollective.com/oauth/authorize
  evidence: OpenCollective implements the standard OAuth 2.0 Authorization Code Grant Flow.
  flows:
  - authorization_code
  how_to_obtain: Create an OAuth app in the Open Collective dashboard to get a client ID and client secret, then use the Authorization Code Grant flow to obtain an access token.
  name: OpenCollective OAuth
  scopes:
  - email
  - incognito
  - account
  - expenses
  - orders
  - transactions
  - virtualCards
  - updates
  - conversations
  - webhooks
  - host
  - exportRequests
  type: oauth2
slug: pokeapi-authentication
source_filename: pokeapi-authentication.yml
source_heading: Authentication Profile
source_url: https://documentation.opencollective.com/advanced/security-for-accounts/two-factor-authentication.md
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://documentation.opencollective.com/advanced/security-for-accounts/two-factor-authentication.md\nsources:\n- https://documentation.opencollective.com/advanced/security-for-accounts/two-factor-authentication.md\n- https://documentation.opencollective.com/development/oauth.md\n- https://documentation.opencollective.com/development/oauth\n- https://docs.docker.com/security/authentication/oidc-connections/create-manage/\ndescription: OpenCollective authentication\nschemes:\n- type: oauth2\n  name: OpenCollective OAuth\n  evidence: OpenCollective implements the standard OAuth 2.0 Authorization Code Grant Flow.\n  flows:\n  - authorization_code\n  authorize_url: https://opencollective.com/oauth/authorize\n  scopes:\n  - email\n  - incognito\n  - account\n  - expenses\n  - orders\n  - transactions\n  - virtualCards\n  - updates\n  - conversations\n  - webhooks\n  - host\n  - exportRequests\n\
  \  how_to_obtain: Create an OAuth app in the Open Collective dashboard to get a client ID and client secret, then use the Authorization Code Grant\n    flow to obtain an access token.\nnote: No other authentication schemes (apiKey, http‑basic, etc.) are described on the provided pages.\ndocs: https://documentation.opencollective.com/advanced/security-for-accounts/two-factor-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/pokeapi/authentication/pokeapi-authentication.yml
summary_line: 1 scheme
tags:
- Pokémon
- Open Source
- Open Data
- REST
- GraphQL
- Gaming
- Educational
- Community
---
