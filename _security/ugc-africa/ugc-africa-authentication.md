---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ugc-africa-openapi-generated.yml
  format: yaml
  label: UGC API
  slug: ugc-africa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ugc-africa/openapi/_ae-authored/ugc-africa-openapi-generated.yml
auth_types: []
description: Authentication methods published by UGC
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: UGC Authentication
name_suffix: Authentication
oauth_flows: []
overview: UGC declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: UGC
provider_slug: ugc-africa
scheme_count: 2
schemes:
- evidence: 'All authenticated requests: http Copy Authorization: Bearer UGSK_live_<key>'
  header: Authorization
  how_to_obtain: Create a key via POST /developer/api-keys (or /partners/api-keys) in the Developer Console; the key is returned once as UGSK_live_<64-hex>.
  location: header
  name: API Key
  type: http-bearer
- authorize_url: https://api.ugc.africa/automation/oauth/authorize
  evidence: Third-party apps (Zapier, Make, n8n) use authorization code + PKCE against the Automation OAuth endpoints.
  how_to_obtain: Register a platform client to obtain a client_id, then perform the Authorization Code with PKCE flow using the authorize and token endpoints.
  name: Automation OAuth (PKCE)
  token_url: https://api.ugc.africa/automation/oauth/token
  type: oauth2
slug: ugc-africa-authentication
source_filename: ugc-africa-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.ugc.africa/en/docs/guides/authentication-overview
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.ugc.africa/en/docs/guides/authentication-overview\nsources:\n- https://developer.ugc.africa/en/docs/guides/authentication-overview\n- https://developer.ugc.africa/en/docs/api/auth/api-keys\n- https://developer.ugc.africa/en/docs/api/automation/oauth\n- https://developer.ugc.africa/en/docs/api/ai-agents/agent-api\ndescription: Authentication methods published by UGC\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'All authenticated requests: http Copy Authorization: Bearer UGSK_live_<key>'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key via POST /developer/api-keys (or /partners/api-keys) in the Developer Console; the key is returned once as UGSK_live_<64-hex>.\n- type: oauth2\n  name: Automation OAuth (PKCE)\n  evidence: Third-party apps (Zapier, Make, n8n) use authorization code + PKCE against the Automation OAuth endpoints.\n\
  \  token_url: https://api.ugc.africa/automation/oauth/token\n  authorize_url: https://api.ugc.africa/automation/oauth/authorize\n  how_to_obtain: Register a platform client to obtain a client_id, then perform the Authorization Code with PKCE flow using the authorize and\n    token endpoints.\ndocs: https://developer.ugc.africa/en/docs/guides/authentication-overview\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/ugc-africa/authentication/ugc-africa-authentication.yml
summary_line: 2 schemes
tags:
- Advertising
- Creator Economy
- Performance Marketing
- API Platform
- Africa
- Company
---
