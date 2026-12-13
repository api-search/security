---
anonymous_access: false
api_key_in: []
api_specs:
- filename: voixcall-com-account-api-openapi.yml
  format: yaml
  label: VoixCall Account API
  slug: voixcall-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-account-api-openapi.yml
- filename: voixcall-com-calls-api-openapi.yml
  format: yaml
  label: VoixCall Calls API
  slug: voixcall-com-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-calls-api-openapi.yml
- filename: voixcall-com-contacts-api-openapi.yml
  format: yaml
  label: VoixCall Contacts API
  slug: voixcall-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-contacts-api-openapi.yml
- filename: voixcall-com-credits-api-openapi.yml
  format: yaml
  label: VoixCall Credits API
  slug: voixcall-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-credits-api-openapi.yml
- filename: voixcall-com-messages-api-openapi.yml
  format: yaml
  label: VoixCall Messages API
  slug: voixcall-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-messages-api-openapi.yml
- filename: voixcall-com-numbers-api-openapi.yml
  format: yaml
  label: VoixCall Numbers API
  slug: voixcall-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-numbers-api-openapi.yml
- filename: voixcall-com-rates-api-openapi.yml
  format: yaml
  label: VoixCall Rates API
  slug: voixcall-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-rates-api-openapi.yml
- filename: voixcall-com-sign-up-api-openapi.yml
  format: yaml
  label: VoixCall Sign up API
  slug: voixcall-com-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-sign-up-api-openapi.yml
- filename: voixcall-com-transcripts-api-openapi.yml
  format: yaml
  label: VoixCall Transcripts API
  slug: voixcall-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-transcripts-api-openapi.yml
auth_types: []
description: Authentication schemes as published on the VoixCall quickstart page.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: VoixCall Authentication
name_suffix: Authentication
oauth_flows: []
overview: VoixCall declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: VoixCall
provider_slug: voixcall-com
scheme_count: 1
schemes:
- authorize_url: https://api.voixcall.com/oauth/authorize
  evidence: The API accepts OAuth 2.1 access tokens (and, once the Settings screen for them ships, personal API keys).
  flows:
  - authorization_code
  how_to_obtain: Register a public client via dynamic client registration (POST https://api.voixcall.com/oauth/register) and then perform the standard authorization‑code flow with PKCE as described.
  name: OAuth 2.1
  scopes:
  - rates:read
  - credits:read
  - calls:read
  - contacts:read
  - numbers:read
  type: oauth2
slug: voixcall-com-authentication
source_filename: voixcall-com-authentication.yml
source_heading: Authentication Profile
source_url: https://voixcall.com/developers/quickstart
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://voixcall.com/developers/quickstart\nsources:\n- https://voixcall.com/developers/quickstart\ndescription: Authentication schemes as published on the VoixCall quickstart page.\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: The API accepts OAuth 2.1 access tokens (and, once the Settings screen for them ships, personal API keys).\n  flows:\n  - authorization_code\n  authorize_url: https://api.voixcall.com/oauth/authorize\n  scopes:\n  - rates:read\n  - credits:read\n  - calls:read\n  - contacts:read\n  - numbers:read\n  how_to_obtain: Register a public client via dynamic client registration (POST https://api.voixcall.com/oauth/register) and then perform the\n    standard authorization‑code flow with PKCE as described.\ndocs: https://voixcall.com/developers/quickstart\n"
source_yaml_url: https://artifacts.apis.io/voixcall-com/authentication/voixcall-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Telephony
- International Calls
- Software-as-a-Service
- Communications
---
