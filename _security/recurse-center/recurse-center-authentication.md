---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Recurse Center Authentication
name_suffix: Authentication
oauth_flows: []
overview: Recurse Center declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Recurse Center
provider_slug: recurse-center
scheme_count: 2
schemes:
- authorizationUrl: https://www.recurse.com/oauth/authorize
  evidence: https://github.com/recursecenter/blaggregator/blob/master/home/oauth.py
  flow: authorizationCode
  name: oauth2
  note: AUTHORIZATION_URL, ACCESS_TOKEN_URL (POST), REFRESH_TOKEN_URL and SCOPE_SEPARATOR as declared in Recurse Center's blaggregator OAuth backend; the extra data stored is id, expires_in and refresh_token.
  refresh: true
  scope_separator: ','
  tokenUrl: https://www.recurse.com/oauth/token
  type: oauth2
- evidence: https://github.com/recursecenter/pairing-bot/blob/main/recurse/client.go
  in: query
  name: access_token_query
  note: pairing-bot's client sets params.Set("access_token", ...) on every GET and offers a StaticAccessToken option for a fixed (personal) token.
  parameter: access_token
  type: apiKey
slug: recurse-center-authentication
source_filename: recurse-center-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://github.com/recursecenter/blaggregator/blob/master/home/oauth.py\nsummary: >-\n  The Recurse Center API (https://www.recurse.com/api/v1) is used by Recurse Center's own open-source\n  apps with OAuth 2.0 authorization-code tokens issued by www.recurse.com, or with a static personal\n  access token. Both of the provider's clients pass the token as an access_token query parameter.\n  The provider's API reference (github.com/recursecenter/wiki/wiki/Recurse-Center-API, cited in its own\n  client code) is not publicly readable (HTTP 404 to an anonymous browser), so scopes and token\n  lifetimes are not published to outsiders. Endpoints were read from source, never called.\ndocs: null\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  authorizationUrl: https://www.recurse.com/oauth/authorize\n  tokenUrl: https://www.recurse.com/oauth/token\n  refresh: true\n  scope_separator: ','\n  evidence: https://github.com/recursecenter/blaggregator/blob/master/home/oauth.py\n\
  \  note: AUTHORIZATION_URL, ACCESS_TOKEN_URL (POST), REFRESH_TOKEN_URL and SCOPE_SEPARATOR as declared in Recurse Center's blaggregator OAuth backend; the extra data stored is id, expires_in and refresh_token.\n- name: access_token_query\n  type: apiKey\n  in: query\n  parameter: access_token\n  evidence: https://github.com/recursecenter/pairing-bot/blob/main/recurse/client.go\n  note: pairing-bot's client sets params.Set(\"access_token\", ...) on every GET and offers a StaticAccessToken option for a fixed (personal) token.\n"
source_yaml_url: https://artifacts.apis.io/recurse-center/authentication/recurse-center-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Education
- Programming
- Community
- Recruiting
- OAuth
- New York City
---
