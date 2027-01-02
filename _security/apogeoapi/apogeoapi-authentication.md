---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods published on the ApogeoAPI documentation.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ApogeoAPI Authentication
name_suffix: Authentication
oauth_flows: []
overview: ApogeoAPI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ApogeoAPI
provider_slug: apogeoapi
scheme_count: 2
schemes:
- evidence: Every request needs an X-API-Key header.
  header: X-API-Key
  how_to_obtain: Get your key from the dashboard — free tier or 14‑day trial, no credit card.
  location: header
  name: API Key
  type: apiKey
- evidence: 'JWT with refresh tokens (access token: 15 min, refresh: 7 days)'
  name: JWT
  type: http-bearer
slug: apogeoapi-authentication
source_filename: apogeoapi-authentication.yml
source_heading: Authentication Profile
source_url: https://api.apogeoapi.com/api/docs#tag/api-keys
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.apogeoapi.com/api/docs#tag/api-keys\nsources:\n- https://api.apogeoapi.com/api/docs#tag/api-keys\n- https://api.apogeoapi.com/api/docs#description/introduction\n- https://apogeoapi.com/docs/quickstart/curl\n- https://apogeoapi.com/docs/quickstart/javascript\ndescription: Authentication methods published on the ApogeoAPI documentation.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Every request needs an X-API-Key header.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Get your key from the dashboard — free tier or 14‑day trial, no credit card.\n- type: http-bearer\n  name: JWT\n  evidence: 'JWT with refresh tokens (access token: 15 min, refresh: 7 days)'\ndocs: https://api.apogeoapi.com/api/docs#tag/api-keys\n"
source_yaml_url: https://artifacts.apis.io/apogeoapi/authentication/apogeoapi-authentication.yml
summary_line: 2 schemes
tags:
- Geocoding
- Public APIs
- Location Data
- Foreign Exchange
- REST API
---
