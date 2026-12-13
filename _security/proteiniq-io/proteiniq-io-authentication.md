---
anonymous_access: false
api_key_in: []
api_specs:
- filename: proteiniq-io-api-openapi.json
  format: json
  label: ProteinIQ Public API API
  slug: proteiniq-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proteiniq-io/openapi/_original/proteiniq-io-api-openapi.json
auth_types: []
description: Authentication - ProteinIQ
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ProteinIQ.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: ProteinIQ.io declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ProteinIQ.io
provider_slug: proteiniq-io
scheme_count: 2
schemes:
- evidence: 'Send the complete key in the Authorization header:'
  header: Authorization
  how_to_obtain: Create a workspace API key in Settings > API keys, then copy the full key (pq_live_<keyId>_<secret>) and store it securely.
  location: header
  name: Authorization
  type: http-bearer
- evidence: You can authenticate with a workspace API key or, when OAuth is enabled on the endpoint, sign in through Clerk from a compatible client.
  how_to_obtain: Enable OAuth on the MCP endpoint and follow the sign‑in and consent flow using a client that supports OAuth discovery and Clerk.
  name: OAuth (Clerk)
  type: oauth2
slug: proteiniq-io-authentication
source_filename: proteiniq-io-authentication.yml
source_heading: Authentication Profile
source_url: https://proteiniq.io/docs/api/authentication
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://proteiniq.io/docs/api/authentication\nsources:\n- https://proteiniq.io/docs/api/authentication\n- https://proteiniq.io/docs/api/mcp\n- https://proteiniq.io/docs/api/quickstart\n- https://proteiniq.io/docs/api/python-sdk\ndescription: Authentication - ProteinIQ\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'Send the complete key in the Authorization header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a workspace API key in Settings > API keys, then copy the full key (pq_live_<keyId>_<secret>) and store it securely.\n- type: oauth2\n  name: OAuth (Clerk)\n  evidence: You can authenticate with a workspace API key or, when OAuth is enabled on the endpoint, sign in through Clerk from a compatible client.\n  how_to_obtain: Enable OAuth on the MCP endpoint and follow the sign‑in and consent flow using a client that supports OAuth\
  \ discovery and Clerk.\ndocs: https://proteiniq.io/docs/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/proteiniq-io/authentication/proteiniq-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Bioinformatics
- Cloud
- GPU
- Platform
---
