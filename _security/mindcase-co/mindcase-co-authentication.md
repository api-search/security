---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mindcase-co-developer-api-api-openapi.yml
  format: yaml
  label: Mindcase Developer API
  slug: mindcase-co-developer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindcase-co/openapi/mindcase-co-developer-api-api-openapi.yml
auth_types: []
description: Authentication schemes for Mindcase API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Mindcase Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mindcase declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Mindcase
provider_slug: mindcase-co
scheme_count: 1
schemes:
- evidence: Authenticate every request with your Mindcase API key. Every request needs your API key as a Bearer token, except the public catalog endpoints ( GET /v1/data/all and GET /v1/data/{group}/{slug} ).
  header: Authorization
  how_to_obtain: Get your key at console.mindcase.co. Keys start with mk_live_.
  location: header
  name: Mindcase API Key
  type: http-bearer
slug: mindcase-co-authentication
source_filename: mindcase-co-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.mindcase.co/authentication
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.mindcase.co/authentication\nsources:\n- https://docs.mindcase.co/authentication\n- https://docs.mindcase.co/apis/crypto/token-holders\n- https://docs.mindcase.co/quickstart\ndescription: Authentication schemes for Mindcase API\nschemes:\n- type: http-bearer\n  name: Mindcase API Key\n  evidence: Authenticate every request with your Mindcase API key. Every request needs your API key as a Bearer token, except the public catalog\n    endpoints ( GET /v1/data/all and GET /v1/data/{group}/{slug} ).\n  location: header\n  header: Authorization\n  how_to_obtain: Get your key at console.mindcase.co. Keys start with mk_live_.\ndocs: https://docs.mindcase.co/authentication\n"
source_yaml_url: https://artifacts.apis.io/mindcase-co/authentication/mindcase-co-authentication.yml
summary_line: 1 scheme
tags:
- Web Data APIs
- AI Agents
- LinkedIn data
- Google-Maps-Data
- Amazon Data
- Enterprise
- Pay‑per‑record
---
