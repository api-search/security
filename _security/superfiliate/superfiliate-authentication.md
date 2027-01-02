---
anonymous_access: false
api_key_in: []
api_specs:
- filename: superfiliate-openapi-generated.yml
  format: yaml
  label: Superfiliate API
  slug: superfiliate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superfiliate/openapi/_ae-authored/superfiliate-openapi-generated.yml
auth_types: []
description: Authentication uses a Bearer token sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Superfiliate Authentication
name_suffix: Authentication
oauth_flows: []
overview: Superfiliate declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Superfiliate
provider_slug: superfiliate
scheme_count: 1
schemes:
- evidence: 'The Authorization header Join your client_id and client_secret with a colon and send them as a standard bearer token on every request:'
  header: Authorization
  how_to_obtain: Create a client_id / client_secret pair in the Superfiliate app under Settings → Developers and copy the values; the combined value (client_id:client_secret) is sent as the Bearer token.
  location: header
  name: Bearer
  type: http-bearer
slug: superfiliate-authentication
source_filename: superfiliate-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.superfiliate.com/docs/authentication
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.superfiliate.com/docs/authentication\nsources:\n- https://docs.superfiliate.com/docs/authentication\n- https://docs.superfiliate.com/docs/api-keys\n- https://docs.superfiliate.com/docs/getting-started\ndescription: Authentication uses a Bearer token sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'The Authorization header Join your client_id and client_secret with a colon and send them as a standard bearer token on every request:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a client_id / client_secret pair in the Superfiliate app under Settings → Developers and copy the values; the combined\n    value (client_id:client_secret) is sent as the Bearer token.\nnote: No OAuth2 flows are described; authentication is performed via a static Bearer token.\ndocs: https://docs.superfiliate.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/superfiliate/authentication/superfiliate-authentication.yml
summary_line: 1 scheme
tags:
- Influencer Marketing
- Affiliate Marketing
- Creator Management
- Shopify Integration
- Meta Ads
- TikTok Shop
---
