---
anonymous_access: false
api_key_in: []
api_specs:
- filename: catch-club-openapi-generated.yml
  format: yaml
  label: Catch.Club API
  slug: catch-club-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/catch-club/openapi/_ae-authored/catch-club-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Catch.Club Authentication
name_suffix: Authentication
oauth_flows: []
overview: Catch.Club declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Catch.Club
provider_slug: catch-club
scheme_count: 1
schemes:
- description: Send your API key in the X-API-Key header. Each key is scoped to the permissions you enabled when you created it; calling an endpoint without the matching permission returns a 403.
  header: X-API-Key
  in: header
  name: ApiKeyAuth
  permissions_model: per-key permission scopes named per operation (e.g. auctions.viewAuctionInfo, bidding.placeBid, invoices.pay)
  type: apiKey
slug: catch-club-authentication
source_filename: catch-club-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Catch.Club authentication\ngenerated: '2026-12-19'\nmethod: searched\nsource: https://catch.club/api-docs/\ndocs: https://catch.club/api-docs/\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  header: X-API-Key\n  description: Send your API key in the X-API-Key header. Each key is scoped to the permissions you enabled when you created it; calling an endpoint without the matching permission returns a 403.\n  permissions_model: per-key permission scopes named per operation (e.g. auctions.viewAuctionInfo, bidding.placeBid, invoices.pay)\n"
source_yaml_url: https://artifacts.apis.io/catch-club/authentication/catch-club-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Domains
- Domain Auctions
- Domain Backorders
- DNS
- Registrars
---
