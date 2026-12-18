---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Gigwell Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gigwell declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Gigwell
provider_slug: gigwell
scheme_count: 1
schemes:
- description: All endpoints require a Personal Access Token (PAT). Mint one from your account's Security tab in the Gigwell UI, then send it as a Bearer token.
  header: 'Authorization: Bearer <PAT>'
  issuance: Self-service in the Gigwell UI (account Security tab)
  name: PersonalAccessToken
  non_interactive: true
  scheme: bearer
  type: http
slug: gigwell-authentication
source_filename: gigwell-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.gigwell.com/docs/gigwell-api/gigwell-public-api\ndocs: https://docs.gigwell.com/docs/gigwell-api/gigwell-public-api\nschemes:\n- name: PersonalAccessToken\n  type: http\n  scheme: bearer\n  description: All endpoints require a Personal Access Token (PAT). Mint one from your account's Security tab in the Gigwell UI, then send it as a Bearer token.\n  header: 'Authorization: Bearer <PAT>'\n  issuance: Self-service in the Gigwell UI (account Security tab)\n  non_interactive: true\nauthorization:\n  model: role-per-organization\n  notes:\n  - \"Create Deal: The account that minted the token needs the api role on entityId (https://docs.gigwell.com/docs/gigwell-api/create-deal).\"\n  - \"List Deleted Items: The caller must hold the owner role on that organization; other members are refused with HTTP 403 (https://docs.gigwell.com/docs/gigwell-api/list-deleted-items).\"\noauth2: false\nnote: No OAuth 2.0 flow or scopes\
  \ are documented; access is governed by the token owner's roles on each organization (entityId).\n"
source_yaml_url: https://artifacts.apis.io/gigwell/authentication/gigwell-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Booking Management
- Live Entertainment
- Music Industry
- Talent Agencies
- Events
- Ticketing
---
