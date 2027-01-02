---
anonymous_access: true
api_key_in: []
api_specs:
- filename: forsaleorlease-com-openapi-generated.yml
  format: yaml
  label: ForSaleOrLease.com API
  slug: forsaleorlease-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forsaleorlease-com/openapi/_ae-authored/forsaleorlease-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ForSaleOrLease.com Authentication
name_suffix: Authentication
oauth_flows: []
overview: ForSaleOrLease.com declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ForSaleOrLease.com
provider_slug: forsaleorlease-com
scheme_count: 2
schemes:
- applies_to:
  - POST /api/v1/listings
  - A2A skill submit-listing
  evidence:
  - https://forsaleorlease.com/developers
  - https://forsaleorlease.com/.well-known/agent-card.json
  header: X-API-Key
  in: header
  name: apiKey
  obtain: Email info@forsaleorlease.com to request a key (no self-serve signup).
  quote: An agent must send an active key in the `X-API-Key` header. Email info@forsaleorlease.com to request a key.
  type: apiKey
- applies_to:
  - GET /api/v1/listings
  - GET /api/v1/listings/{id}
  - A2A skills search-listings, get-listing
  evidence:
  - https://forsaleorlease.com/developers
  name: anonymous
  quote: Search and listing details do not need an API key.
  type: none
slug: forsaleorlease-com-authentication
source_filename: forsaleorlease-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://forsaleorlease.com/developers\ndocs: https://forsaleorlease.com/developers\nsummary: Search and listing-detail reads (REST GET /api/v1/listings and the A2A search-listings / get-listing skills) need no credentials. Submitting a listing (POST /api/v1/listings or the A2A submit-listing skill) requires an active key in the X-API-Key header, issued by email on request to info@forsaleorlease.com. The A2A agent card declares the same apiKey scheme.\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: X-API-Key\n  applies_to:\n  - POST /api/v1/listings\n  - A2A skill submit-listing\n  obtain: Email info@forsaleorlease.com to request a key (no self-serve signup).\n  quote: An agent must send an active key in the `X-API-Key` header. Email info@forsaleorlease.com to request a key.\n  evidence:\n  - https://forsaleorlease.com/developers\n  - https://forsaleorlease.com/.well-known/agent-card.json\n- name: anonymous\n\
  \  type: none\n  applies_to:\n  - GET /api/v1/listings\n  - GET /api/v1/listings/{id}\n  - A2A skills search-listings, get-listing\n  quote: Search and listing details do not need an API key.\n  evidence:\n  - https://forsaleorlease.com/developers\n"
source_yaml_url: https://artifacts.apis.io/forsaleorlease-com/authentication/forsaleorlease-com-authentication.yml
summary_line: 2 schemes
tags:
- Commercial Real Estate
- Marketplace
- Listings
- Property Sale
- Property Lease
- Brokerage
- Buyers
- Tenants
---
