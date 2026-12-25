---
anonymous_access: true
api_key_in: []
api_specs:
- filename: piyora-io-listings-api-openapi.yml
  format: yaml
  label: Piyora Listings API
  slug: piyora-io-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piyora-io/openapi/piyora-io-listings-api-openapi.yml
- filename: piyora-io-tools-api-openapi.yml
  format: yaml
  label: Piyora Tools API
  slug: piyora-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piyora-io/openapi/piyora-io-tools-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Piyora Authentication
name_suffix: Authentication
oauth_flows: []
overview: Piyora declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Piyora
provider_slug: piyora-io
scheme_count: 3
schemes:
- applies_to:
  - search_listings
  - get_listing
  - search_requests
  - compare_listings
  - read_passport
  - local_options
  - live_auctions
  - demand_summary
  - plan_bundle
  - prepare_listing
  evidence: '"Public searches need no credentials." / "Run this public search in a terminal. No API key needed." (https://piyora.io/docs)'
  id: none
  type: none
- applies_to:
  - publish_listing
  evidence: 'publish_listing: "Requires a confidential one-use approval valid for 10 minutes. No credentials or field changes are accepted." (openapi.json); SKILL.md: "a single-use approval issued by the seller for that exact draft. It expires after ten minutes."'
  format: ^[A-Za-z0-9_-]{32}$
  id: seller-approval
  in: body
  name: approval
  note: The seller signs in on piyora.io to review the draft and issue the approval; docs say never to put the approval in a URL, log or command argument.
  type: one-use-approval
- applies_to:
  - negotiation_status
  - propose_price
  evidence: 'Docs: "A buyer can enable two extra MCP tools for a single listing. The host holds the permission, never the prompt." The published CLI (https://piyora.io/cli.mjs) sends "authorization: Bearer $PIYORA_MANDATE" (a 64-hex host mandate) in mcp mode when PIYORA_ORIGIN is set.'
  id: host-mandate
  method: derived
  note: Derived from the provider-published CLI source; the mandate issuance flow is not documented. Not exercised.
  scheme: bearer
  type: http
slug: piyora-io-authentication
source_filename: piyora-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Piyora authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://piyora.io/docs\ndocs: https://piyora.io/docs\nsummary: >-\n  The OpenAPI (piyora.io/openapi.json, 3.1.0, info.version 0.9.0) declares no securitySchemes and no\n  security requirement. Public discovery (search_listings and the other GET tools) needs no credentials:\n  \"Public searches need no credentials\" and \"No API key needed\" (piyora.io/docs). Seller publishing is\n  authorized per draft by a one-use seller approval rather than an API key.\nschemes:\n- id: none\n  type: none\n  applies_to: [search_listings, get_listing, search_requests, compare_listings, read_passport, local_options, live_auctions, demand_summary, plan_bundle, prepare_listing]\n  evidence: '\"Public searches need no credentials.\" / \"Run this public search in a terminal. No API key needed.\" (https://piyora.io/docs)'\n- id: seller-approval\n  type: one-use-approval\n  in: body\n  name: approval\n  format: '^[A-Za-z0-9_-]{32}$'\n\
  \  applies_to: [publish_listing]\n  evidence: 'publish_listing: \"Requires a confidential one-use approval valid for 10 minutes. No credentials or field changes are accepted.\" (openapi.json); SKILL.md: \"a single-use approval issued by the seller for that exact draft. It expires after ten minutes.\"'\n  note: The seller signs in on piyora.io to review the draft and issue the approval; docs say never to put the approval in a URL, log or command argument.\n- id: host-mandate\n  type: http\n  scheme: bearer\n  applies_to: [negotiation_status, propose_price]\n  evidence: 'Docs: \"A buyer can enable two extra MCP tools for a single listing. The host holds the permission, never the prompt.\" The published CLI (https://piyora.io/cli.mjs) sends \"authorization: Bearer $PIYORA_MANDATE\" (a 64-hex host mandate) in mcp mode when PIYORA_ORIGIN is set.'\n  method: derived\n  note: Derived from the provider-published CLI source; the mandate issuance flow is not documented. Not exercised.\n"
source_yaml_url: https://artifacts.apis.io/piyora-io/authentication/piyora-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Marketplace
- E-Commerce
- Classifieds
- AI Agents
- MCP
- Listings
- Search
---
