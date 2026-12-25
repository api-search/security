---
anonymous_access: true
api_key_in: []
api_specs:
- filename: noukaz-mu-agence-api-openapi.yml
  format: yaml
  label: Noukaz Agence API
  slug: noukaz-mu-agence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noukaz-mu/openapi/noukaz-mu-agence-api-openapi.yml
auth_types:
- http
- none
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Noukaz Authentication
name_suffix: Authentication
oauth_flows: []
overview: Noukaz secures its APIs with http and none across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Noukaz
provider_slug: noukaz-mu
scheme_count: 2
schemes:
- applies_to: Noukaz Agency API (https://noukaz.mu/api/agence/)
  description: An API key carried by the Authorization header. The key belongs to one agency and opens that agency only (not the admin, private documents, screening or billing). It is shown once when created in the agency portal (Compte → Connecteurs) and is revoked in the same place; a revoked key stops answering immediately. Two keys can coexist during rotation.
  eligibility: Recalculated on every call; the connector is reserved for the Pro Max plan, and an agency that leaves it has its key suspended (403 abonnement_expire), working again when it returns.
  header: 'Authorization: Bearer VOTRE_CLE'
  name: cleApi
  notes: The docs say "Never request a new key on a 403 — read the error code." A 401 does not say whether the key is missing, invalid or revoked.
  scheme: bearer
  sources:
  - openapi/noukaz-mu-openapi.yml
  - https://noukaz.mu/developers/
  type: http
- applies_to: Noukaz MCP server (https://noukaz.mu/mcp)
  description: 'Authentication "None: everything the connector serves is already public on the site." No Noukaz account or key is required.'
  name: mcp-keyless
  sources:
  - https://noukaz.mu/ai-connector/
  type: none
slug: noukaz-mu-authentication
source_filename: noukaz-mu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://noukaz.mu/developers/\ndocs: https://noukaz.mu/developers/\nsummary:\n  types:\n  - http\n  - none\nschemes:\n- name: cleApi\n  type: http\n  scheme: bearer\n  applies_to: Noukaz Agency API (https://noukaz.mu/api/agence/)\n  header: 'Authorization: Bearer VOTRE_CLE'\n  description: An API key carried by the Authorization header. The key belongs to one agency and opens\n    that agency only (not the admin, private documents, screening or billing). It is shown once when\n    created in the agency portal (Compte → Connecteurs) and is revoked in the same place; a revoked key\n    stops answering immediately. Two keys can coexist during rotation.\n  eligibility: Recalculated on every call; the connector is reserved for the Pro Max plan, and an agency\n    that leaves it has its key suspended (403 abonnement_expire), working again when it returns.\n  notes: The docs say \"Never request a new key on a 403 — read the error\
  \ code.\" A 401 does not say\n    whether the key is missing, invalid or revoked.\n  sources:\n  - openapi/noukaz-mu-openapi.yml\n  - https://noukaz.mu/developers/\n- name: mcp-keyless\n  type: none\n  applies_to: Noukaz MCP server (https://noukaz.mu/mcp)\n  description: 'Authentication \"None: everything the connector serves is already public on the site.\"\n    No Noukaz account or key is required.'\n  sources:\n  - https://noukaz.mu/ai-connector/\n"
source_yaml_url: https://artifacts.apis.io/noukaz-mu/authentication/noukaz-mu-authentication.yml
summary_line: http/none · 2 schemes
tags:
- Company
- Real Estate
- Property Listings
- Mauritius
- MCP
- Property Valuation
---
