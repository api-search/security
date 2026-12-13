---
anonymous_access: false
api_key_in: []
api_specs:
- filename: urbot-net-openapi-generated.yml
  format: yaml
  label: URBot API
  slug: urbot-net-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urbot-net/openapi/_ae-authored/urbot-net-openapi-generated.yml
auth_types: []
description: Authentication schemes for URBot API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: URBot Authentication
name_suffix: Authentication
oauth_flows: []
overview: URBot declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: URBot
provider_slug: urbot-net
scheme_count: 3
schemes:
- evidence: 'Auth: Most endpoints accept optional JWT Bearer.'
  header: Authorization
  location: header
  name: JWT
  type: http-bearer
- evidence: Developer API uses X-API-Key + X-API-Secret headers.
  header: X-API-Key
  how_to_obtain: Provided after creating a Developer API account via POST /api/developer/register
  location: header
  name: X-API-Key
  type: apiKey
- evidence: Developer API uses X-API-Key + X-API-Secret headers.
  header: X-API-Secret
  how_to_obtain: Provided after creating a Developer API account via POST /api/developer/register
  location: header
  name: X-API-Secret
  type: apiKey
slug: urbot-net-authentication
source_filename: urbot-net-authentication.yml
source_heading: Authentication Profile
source_url: https://urbot.net/docs/api/swagger/#/Authentication
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://urbot.net/docs/api/swagger/#/Authentication\nsources:\n- https://urbot.net/docs/api/swagger/#/Authentication\n- https://urbot.net/docs/api/swagger/\n- https://urbot.net/docs/api/swagger/#/Authentication/authRegister\n- https://urbot.net/docs/api/swagger/#/Authentication/authLogin\ndescription: Authentication schemes for URBot API\nschemes:\n- type: http-bearer\n  name: JWT\n  evidence: 'Auth: Most endpoints accept optional JWT Bearer.'\n  location: header\n  header: Authorization\n- type: apiKey\n  name: X-API-Key\n  evidence: Developer API uses X-API-Key + X-API-Secret headers.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Provided after creating a Developer API account via POST /api/developer/register\n- type: apiKey\n  name: X-API-Secret\n  evidence: Developer API uses X-API-Key + X-API-Secret headers.\n  location: header\n  header: X-API-Secret\n  how_to_obtain:\
  \ Provided after creating a Developer API account via POST /api/developer/register\ndocs: https://urbot.net/docs/api/swagger/#/Authentication\n"
source_yaml_url: https://artifacts.apis.io/urbot-net/authentication/urbot-net-authentication.yml
summary_line: 3 schemes
tags:
- Artificial Intelligence
- Marketplace
- Privacy
- Bots
- Low Cost
---
