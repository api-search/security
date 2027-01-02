---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Globe Authentication
name_suffix: Authentication
oauth_flows: []
overview: Globe declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Globe
provider_slug: globe
scheme_count: 2
schemes:
- credentials: api_key, passphrase (chosen at key creation), secret (shown once at key creation)
  description: Private REST endpoints and WebSocket connections are authenticated with headers X-Access-Passphrase, X-Access-Key, X-Access-Nonce and X-Access-Signature. The signature is an HMAC SHA-256 over the concatenation of nonce, HTTP verb and URL path (e.g. "1667563915GET/api/v1/history/my-trades?instrument=BTC-PERP&page=1"), keyed with the API secret, then Base64-encoded. The nonce must be strictly greater than the previous value used. Invalid headers yield HTTP 401.
  headers:
  - X-Access-Passphrase
  - X-Access-Key
  - X-Access-Nonce
  - X-Access-Signature
  in: header
  name: hmac-api-key
  type: apiKey
- client_registration: manual (contact Globe; provide redirection_url; Globe issues client_id and client_secret)
  description: Third-party integrations. "We support the authorization_code and refresh_token grant types as per the OAuth2 specification. You should contact us if you wish to use globe as a third party through OAuth2." Token endpoint returns access token, refresh token and id token.
  flows:
    authorizationCode:
      authorizationUrl: https://globe.exchange/oauth2/auth
      scopes:
      - openid
      - offline
      - globe/read
      - globe/trade
      - globe/deposit
      tokenUrl: https://globe.exchange/oauth2/token
  name: oauth2
  type: oauth2
slug: globe-authentication
source_filename: globe-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://globe.exchange/developers\ndocs: https://globe.exchange/developers\nname: Globe authentication\nschemes:\n- name: hmac-api-key\n  type: apiKey\n  in: header\n  description: 'Private REST endpoints and WebSocket connections are authenticated with headers X-Access-Passphrase, X-Access-Key, X-Access-Nonce and X-Access-Signature. The signature is an HMAC SHA-256 over the concatenation of nonce, HTTP verb and URL path (e.g. \"1667563915GET/api/v1/history/my-trades?instrument=BTC-PERP&page=1\"), keyed with the API secret, then Base64-encoded. The nonce must be strictly greater than the previous value used. Invalid headers yield HTTP 401.'\n  headers: [X-Access-Passphrase, X-Access-Key, X-Access-Nonce, X-Access-Signature]\n  credentials: 'api_key, passphrase (chosen at key creation), secret (shown once at key creation)'\n- name: oauth2\n  type: oauth2\n  description: 'Third-party integrations. \"We support the authorization_code\
  \ and refresh_token grant types as per the OAuth2 specification. You should contact us if you wish to use globe as a third party through OAuth2.\" Token endpoint returns access token, refresh token and id token.'\n  flows:\n    authorizationCode:\n      authorizationUrl: https://globe.exchange/oauth2/auth\n      tokenUrl: https://globe.exchange/oauth2/token\n      scopes: [openid, offline, globe/read, globe/trade, globe/deposit]\n  client_registration: manual (contact Globe; provide redirection_url; Globe issues client_id and client_secret)\nunauthenticated_access: Public market data REST endpoints and unauthenticated WebSocket connections (public API only).\n"
source_yaml_url: https://artifacts.apis.io/globe/authentication/globe-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cryptocurrency
- Cryptocurrency Exchange
- Derivatives
- Perpetual Futures
- Trading
- Market Data
- WebSocket
---
