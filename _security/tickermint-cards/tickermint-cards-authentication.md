---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tickermint-cards-openapi-generated.yml
  format: yaml
  label: TickerMint API
  slug: tickermint-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickermint-cards/openapi/_ae-authored/tickermint-cards-openapi-generated.yml
auth_types: []
description: TickerMint API uses an API key passed in the X-API-Key header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TickerMint Authentication
name_suffix: Authentication
oauth_flows: []
overview: TickerMint declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TickerMint
provider_slug: tickermint-cards
scheme_count: 1
schemes:
- evidence: 'curl -H "X-API-Key: $TICKERMINT_API_KEY" "https://api.tickermint.cards/desk/movers?game=pokemon&days=7"'
  header: X-API-Key
  how_to_obtain: Create the key at https://tickermint.cards/sheets.
  location: header
  name: X-API-Key
  type: apiKey
slug: tickermint-cards-authentication
source_filename: tickermint-cards-authentication.yml
source_heading: Authentication Profile
source_url: https://tickermint.cards/docs/quickstart.md
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tickermint.cards/docs/quickstart.md\nsources:\n- https://tickermint.cards/docs/quickstart.md\ndescription: TickerMint API uses an API key passed in the X-API-Key header.\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'curl -H \"X-API-Key: $TICKERMINT_API_KEY\" \"https://api.tickermint.cards/desk/movers?game=pokemon&days=7\"'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create the key at https://tickermint.cards/sheets.\ndocs: https://tickermint.cards/docs/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/tickermint-cards/authentication/tickermint-cards-authentication.yml
summary_line: 1 scheme
tags:
- Trading Cards
- Pricing Data
- JSON
- CSV
---
