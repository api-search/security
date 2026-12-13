---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tastyrock-items-api-openapi.yml
  format: yaml
  label: TastyRock Items API
  slug: tastyrock-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tastyrock/openapi/tastyrock-items-api-openapi.yml
- filename: tastyrock-market-api-openapi.yml
  format: yaml
  label: TastyRock Market API
  slug: tastyrock-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tastyrock/openapi/tastyrock-market-api-openapi.yml
- filename: tastyrock-stores-api-openapi.yml
  format: yaml
  label: TastyRock Stores API
  slug: tastyrock-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tastyrock/openapi/tastyrock-stores-api-openapi.yml
auth_types: []
description: Authentication schemes extracted from TastyRock documentation.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TastyRock Authentication
name_suffix: Authentication
oauth_flows: []
overview: TastyRock declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TastyRock
provider_slug: tastyrock
scheme_count: 1
schemes:
- evidence: A phishing page gets a Steam Web API key created on your account.
  name: Steam Web API key
  type: apiKey
slug: tastyrock-authentication
source_filename: tastyrock-authentication.yml
source_heading: Authentication Profile
source_url: https://tastyrock.com/projects/marketplace/guides/how-to-avoid-steam-trade-scams
source_yaml: "generated: '2026-12-05'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tastyrock.com/projects/marketplace/guides/how-to-avoid-steam-trade-scams\nsources:\n- https://tastyrock.com/projects/marketplace/guides/how-to-avoid-steam-trade-scams\ndescription: Authentication schemes extracted from TastyRock documentation.\nschemes:\n- type: apiKey\n  name: Steam Web API key\n  evidence: A phishing page gets a Steam Web API key created on your account.\ndocs: https://tastyrock.com/projects/marketplace/guides/how-to-avoid-steam-trade-scams\n"
source_yaml_url: https://artifacts.apis.io/tastyrock/authentication/tastyrock-authentication.yml
summary_line: 1 scheme
tags:
- Marketplace
- Steam
- P2P
- Music
- Recording
---
