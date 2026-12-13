---
anonymous_access: false
api_key_in: []
api_specs:
- filename: doconomy-impact-finance-openapi-generated.yml
  format: yaml
  label: Doconomy impact finance API
  slug: impact-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doconomy/openapi/_ae-authored/doconomy-impact-finance-openapi-generated.yml
- filename: doconomy-impact-transactions-openapi-generated.yml
  format: yaml
  label: Doconomy impact transactions API
  slug: impact-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doconomy/openapi/_ae-authored/doconomy-impact-transactions-openapi-generated.yml
auth_types: []
description: Authentication is performed by sending an ID token (OpenID Connect JWT) or an opaque token to the Impact Finance backend via a POST request to /users/verify_token. The token is supplied in the request body as a parameter named **token**. The backend validates the token (either locally using a JWKS endpoint for JWTs or by calling the bank’s auth_verify_url for opaque tokens) and creates an encrypted session cookie that is then used for subsequent requests.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Doconomy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Doconomy declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Doconomy
provider_slug: doconomy
scheme_count: 2
schemes:
- evidence: The first web page is loaded by making a POST request to /users/verify_token on the Impact Finance Backend. The request body should contain a token parameter with the end-user's ID token.
  how_to_obtain: The Bank Client App obtains an OpenID Connect ID token (e.g., via the Authorization Code Flow with PKCE) from the Bank Authorization Server.
  location: body
  name: OpenID Connect ID Token
  type: other
- evidence: The Impact Finance App can also be configured to use opaque tokens, requiring a synchronous call to your Authorization Server for validation on each authentication request.
  how_to_obtain: The Bank Client App obtains an opaque token from the Bank Authorization Server; the token is then sent in the POST body to /users/verify_token.
  location: body
  name: Opaque Token
  type: other
slug: doconomy-authentication
source_filename: doconomy-authentication.yml
source_heading: Authentication Profile
source_url: https://customer.doconomy.com/docs/impact-finance/session-handling/authentication
source_yaml: "generated: '2026-11-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://customer.doconomy.com/docs/impact-finance/session-handling/authentication\nsources:\n- https://customer.doconomy.com/docs/impact-finance/session-handling/authentication\ndescription: Authentication is performed by sending an ID token (OpenID Connect JWT) or an opaque token to the Impact Finance backend via a POST\n  request to /users/verify_token. The token is supplied in the request body as a parameter named **token**. The backend validates the token (either\n  locally using a JWKS endpoint for JWTs or by calling the bank’s auth_verify_url for opaque tokens) and creates an encrypted session cookie that\n  is then used for subsequent requests.\nschemes:\n- type: other\n  name: OpenID Connect ID Token\n  evidence: The first web page is loaded by making a POST request to /users/verify_token on the Impact Finance Backend. The request body should\n    contain a token parameter\
  \ with the end-user's ID token.\n  location: body\n  how_to_obtain: The Bank Client App obtains an OpenID Connect ID token (e.g., via the Authorization Code Flow with PKCE) from the Bank Authorization\n    Server.\n- type: other\n  name: Opaque Token\n  evidence: The Impact Finance App can also be configured to use opaque tokens, requiring a synchronous call to your Authorization Server for\n    validation on each authentication request.\n  location: body\n  how_to_obtain: The Bank Client App obtains an opaque token from the Bank Authorization Server; the token is then sent in the POST body to /users/verify_token.\nnote: No standard apiKey, http-bearer, http-basic, oauth2, jwt, hmac, or mtls schemes are described; authentication relies on custom token verification\n  and session cookies.\ndocs: https://customer.doconomy.com/docs/impact-finance/session-handling/authentication\n"
source_yaml_url: https://artifacts.apis.io/doconomy/authentication/doconomy-authentication.yml
summary_line: 2 schemes
tags:
- Fintech
- Sustainability
- Climate
- Finance
- Sweden
- Company
---
