---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods published for Proxy302
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Proxy302 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Proxy302 declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Proxy302
provider_slug: proxy302
scheme_count: 2
schemes:
- evidence: 'Proxy302''s open API ( /open_api/v3 ) authenticates every request with an API key: the Basic username is the key id and the password is the key secret — not your account login password.'
  header: Authorization
  how_to_obtain: 'Create a key in the console (API keys page) and call GET /open_api/v3/user/users/token with username=key id and password=key secret to receive a Basic {token} value, then include it as the Authorization: Basic {token} header.'
  location: header
  name: API key
  type: http-basic
- evidence: 'Both modes use the same credentials from the workbench resource card: host, username, password (HTTP 2222, SOCKS5 3333).'
  how_to_obtain: Copy the username and password from the workbench resource card ("Copy all") and enter them into the system proxy or tool authentication fields.
  location: proxy-auth
  name: Proxy credentials
  type: http-basic
slug: proxy302-authentication
source_filename: proxy302-authentication.yml
source_heading: Authentication Profile
source_url: https://proxy302.com/docs/how-to-obtain-an-api-token/
source_yaml: "generated: '2026-12-05'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://proxy302.com/docs/how-to-obtain-an-api-token/\nsources:\n- https://proxy302.com/docs/how-to-obtain-an-api-token/\n- https://proxy302.com/guides/\n- https://proxy302.com/docs/\n- https://proxy302.com/docs/how-to-use-proxy302/\ndescription: Authentication methods published for Proxy302\nschemes:\n- type: http-basic\n  name: API key\n  evidence: 'Proxy302''s open API ( /open_api/v3 ) authenticates every request with an API key: the Basic username is the key id and the password\n    is the key secret — not your account login password.'\n  location: header\n  header: Authorization\n  how_to_obtain: 'Create a key in the console (API keys page) and call GET /open_api/v3/user/users/token with username=key id and password=key\n    secret to receive a Basic {token} value, then include it as the Authorization: Basic {token} header.'\n- type: http-basic\n  name: Proxy credentials\n\
  \  evidence: 'Both modes use the same credentials from the workbench resource card: host, username, password (HTTP 2222, SOCKS5 3333).'\n  location: proxy-auth\n  how_to_obtain: Copy the username and password from the workbench resource card (\"Copy all\") and enter them into the system proxy or tool authentication\n    fields.\nnote: No OAuth2, API key query, JWT, HMAC, MTLS, or other schemes are documented on the provided pages.\ndocs: https://proxy302.com/docs/how-to-obtain-an-api-token/\n"
source_yaml_url: https://artifacts.apis.io/proxy302/authentication/proxy302-authentication.yml
summary_line: 2 schemes
tags:
- Proxy
- Residential
- ISP
- Data Center
---
