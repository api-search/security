---
anonymous_access: false
api_key_in: []
api_specs:
- filename: supabird-io-account-api-openapi.yml
  format: yaml
  label: SupaBird Account API
  slug: supabird-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-account-api-openapi.yml
- filename: supabird-io-analytics-api-openapi.yml
  format: yaml
  label: SupaBird Analytics API
  slug: supabird-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-analytics-api-openapi.yml
- filename: supabird-io-ideas-api-openapi.yml
  format: yaml
  label: SupaBird Ideas API
  slug: supabird-io-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-ideas-api-openapi.yml
- filename: supabird-io-library-api-openapi.yml
  format: yaml
  label: SupaBird Library API
  slug: supabird-io-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-library-api-openapi.yml
- filename: supabird-io-media-api-openapi.yml
  format: yaml
  label: SupaBird Media API
  slug: supabird-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-media-api-openapi.yml
- filename: supabird-io-posting-slots-api-openapi.yml
  format: yaml
  label: SupaBird Posting slots API
  slug: supabird-io-posting-slots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-posting-slots-api-openapi.yml
- filename: supabird-io-posts-api-openapi.yml
  format: yaml
  label: SupaBird Posts API
  slug: supabird-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-posts-api-openapi.yml
auth_types: []
description: Authentication methods for SupaBird API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SupaBird Authentication
name_suffix: Authentication
oauth_flows: []
overview: SupaBird declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SupaBird
provider_slug: supabird-io
scheme_count: 2
schemes:
- evidence: 'Example Authorization: Bearer sb_live…'
  header: Authorization
  how_to_obtain: Create a key in SupaBird → Profile → API & Apps . The key starts with sb_live_ .
  location: header
  name: Authorization
  type: http-bearer
- authorize_url: /oauth/authorize
  evidence: Apps listed in a marketplace use Connect SupaBird instead of a key. It's OAuth 2.0 with the authorization code flow and the scope supabird . The app sends people to /oauth/authorize , then trades the code at /oauth/token .
  how_to_obtain: Apps need a client id and secret from SupaBird.
  name: Connect SupaBird
  scopes:
  - supabird
  token_url: /oauth/token
  type: oauth2
slug: supabird-io-authentication
source_filename: supabird-io-authentication.yml
source_heading: Authentication Profile
source_url: https://api.supabird.io/v1/docs/authentication
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.supabird.io/v1/docs/authentication\nsources:\n- https://api.supabird.io/v1/docs/authentication\n- https://api.supabird.io/v1/docs\n- https://api.supabird.io/v1/docs/social-sets\n- https://api.supabird.io/v1/docs/pagination\ndescription: Authentication methods for SupaBird API\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'Example Authorization: Bearer sb_live…'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in SupaBird → Profile → API & Apps . The key starts with sb_live_ .\n- type: oauth2\n  name: Connect SupaBird\n  evidence: Apps listed in a marketplace use Connect SupaBird instead of a key. It's OAuth 2.0 with the authorization code flow and the scope\n    supabird . The app sends people to /oauth/authorize , then trades the code at /oauth/token .\n  token_url: /oauth/token\n  authorize_url: /oauth/authorize\n  scopes:\n\
  \  - supabird\n  how_to_obtain: Apps need a client id and secret from SupaBird.\ndocs: https://api.supabird.io/v1/docs/authentication\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/supabird-io/authentication/supabird-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Social Media
- Artificial Intelligence
- Marketing
- Content Generation
---
