---
anonymous_access: false
api_key_in: []
auth_types: []
description: 'The Public API authenticates with API keys only. Send the key as a bearer token: Authorization: Bearer strd_<key> X-API-Key: strd_<key> is also accepted.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Steerd Authentication
name_suffix: Authentication
oauth_flows: []
overview: Steerd declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Steerd
provider_slug: steerd-io
scheme_count: 2
schemes:
- evidence: 'Send the key as a bearer token: Authorization: Bearer strd_<key> X-API-Key: strd_<key> is also accepted.'
  header: Authorization
  how_to_obtain: Keys are created and managed in Settings → API keys.
  location: header
  name: API Key
  type: apiKey
- evidence: 'Send the key as a bearer token: Authorization: Bearer strd_<key> X-API-Key: strd_<key> is also accepted.'
  header: X-API-Key
  how_to_obtain: Keys are created and managed in Settings → API keys.
  location: header
  name: API Key (alternative header)
  type: apiKey
slug: steerd-io-authentication
source_filename: steerd-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.steerd.io/guides/authentication
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.steerd.io/guides/authentication\nsources:\n- https://docs.steerd.io/guides/authentication\n- https://help.steerd.io/settings/api-keys\n- https://help.steerd.io/de/settings/api-keys\n- https://docs.staging.steerd.io/guides/authentication\ndescription: 'The Public API authenticates with API keys only. Send the key as a bearer token: Authorization: Bearer strd_<key> X-API-Key: strd_<key>\n  is also accepted.'\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Send the key as a bearer token: Authorization: Bearer strd_<key> X-API-Key: strd_<key> is also accepted.'\n  location: header\n  header: Authorization\n  how_to_obtain: Keys are created and managed in Settings → API keys.\n- type: apiKey\n  name: API Key (alternative header)\n  evidence: 'Send the key as a bearer token: Authorization: Bearer strd_<key> X-API-Key: strd_<key> is also accepted.'\n  location: header\n\
  \  header: X-API-Key\n  how_to_obtain: Keys are created and managed in Settings → API keys.\nnote: No OAuth2, http-bearer, http-basic, jwt, hmac, mtls, or other schemes are documented.\ndocs: https://docs.steerd.io/guides/authentication\n"
source_yaml_url: https://artifacts.apis.io/steerd-io/authentication/steerd-io-authentication.yml
summary_line: 2 schemes
tags:
- CRM
- Invoicing
- Time Tracking
- Freelancers
- Small Business
---
