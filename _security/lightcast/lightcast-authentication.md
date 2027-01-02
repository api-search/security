---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lightcast-openapi-generated.yml
  format: yaml
  label: Lightcast API
  slug: lightcast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightcast/openapi/_ae-authored/lightcast-openapi-generated.yml
auth_types: []
description: OAuth 2.0 client‑credentials flow using bearer tokens.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Lightcast Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lightcast declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Lightcast
provider_slug: lightcast
scheme_count: 1
schemes:
- evidence: Requests to several Lightcast APIs are authenticated with the standard OAuth2 client-credentials flow using JSON Web Tokens.
  flows:
  - client_credentials
  how_to_obtain: Obtain a client_id and client_secret during API account setup, then POST to the token URL with grant_type=client_credentials and the desired scope.
  name: OAuth2 Client Credentials
  scopes:
  - lightcast_open
  - parse_api
  - classification_api
  - occupation-benchmark
  - naas
  token_url: https://auth.emsicloud.com/connect/token
  type: oauth2
slug: lightcast-authentication
source_filename: lightcast-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.lightcast.dev/guides/oauth-2-0
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.lightcast.dev/guides/oauth-2-0\nsources:\n- https://docs.lightcast.dev/guides/oauth-2-0\n- https://docs.lightcast.dev/apis/resume-classification-api\n- https://docs.lightcast.dev/apis/occupation-benchmark\n- https://docs.lightcast.dev/apis/naas-api\ndescription: OAuth 2.0 client‑credentials flow using bearer tokens.\nschemes:\n- type: oauth2\n  name: OAuth2 Client Credentials\n  evidence: Requests to several Lightcast APIs are authenticated with the standard OAuth2 client-credentials flow using JSON Web Tokens.\n  flows:\n  - client_credentials\n  token_url: https://auth.emsicloud.com/connect/token\n  scopes:\n  - lightcast_open\n  - parse_api\n  - classification_api\n  - occupation-benchmark\n  - naas\n  how_to_obtain: Obtain a client_id and client_secret during API account setup, then POST to the token URL with grant_type=client_credentials\n    and the desired scope.\n\
  docs: https://docs.lightcast.dev/guides/oauth-2-0\n"
source_yaml_url: https://artifacts.apis.io/lightcast/authentication/lightcast-authentication.yml
summary_line: 1 scheme
tags:
- Careers
- Economics
- Labor Market
- Workforce
---
