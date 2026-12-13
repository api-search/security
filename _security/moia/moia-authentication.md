---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: MOIA Authentication
name_suffix: Authentication
oauth_flows: []
overview: MOIA declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: MOIA
provider_slug: moia
scheme_count: 2
schemes:
- api: MOIA Fleet API
  evidence: We use OAuth2 for authorization. You can retrieve an API token using the client credentials flow.
  flow: clientCredentials
  in: gRPC metadata (bearer token)
  name: Fleet API OAuth2 client credentials
  tokenUrl: https://fleet-api.int.eu-central-1.moia-group.io/auth/oauth/token
  type: oauth2
- api: MOIA Trip API
  evidence: We use OAuth2 for authentication and authorization. You can retrieve an API token using the client credentials flow. The OAuth2 endpoint is accessible exclusively via HTTP/2.
  flow: clientCredentials
  name: Trip API OAuth2 client credentials
  source: https://docs.trip-api.moia.io/gettingStarted.html
  type: oauth2
slug: moia-authentication
source_filename: moia-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: MOIA authentication\ngenerated: '2026-12-03'\nmethod: searched\nsource: https://docs.fleet-api.moia.io/guides/authentication.html\ndocs: https://docs.fleet-api.moia.io/guides/authentication.html\nschemes:\n- name: Fleet API OAuth2 client credentials\n  type: oauth2\n  flow: clientCredentials\n  tokenUrl: https://fleet-api.int.eu-central-1.moia-group.io/auth/oauth/token\n  in: gRPC metadata (bearer token)\n  api: MOIA Fleet API\n  evidence: \"We use OAuth2 for authorization. You can retrieve an API token using the client credentials flow.\"\n- name: Trip API OAuth2 client credentials\n  type: oauth2\n  flow: clientCredentials\n  api: MOIA Trip API\n  source: https://docs.trip-api.moia.io/gettingStarted.html\n  evidence: \"We use OAuth2 for authentication and authorization. You can retrieve an API token using the client credentials flow. The OAuth2 endpoint is accessible exclusively via HTTP/2.\"\nnote: Client credentials are issued by MOIA to integration partners; there\
  \ is no self-serve signup. The token endpoint was read from the docs and not called.\n"
source_yaml_url: https://artifacts.apis.io/moia/authentication/moia-authentication.yml
summary_line: 2 schemes
tags:
- Autonomous Mobility
- Ridepooling
- Transportation
- Cities
- Software
---
