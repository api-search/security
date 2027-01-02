---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Shippingbo APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Shippingbo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shippingbo declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Shippingbo
provider_slug: shippingbo
scheme_count: 2
schemes:
- evidence: Authentication with Oauth ... The Oauth2 flow with your app must look like ...
  flows:
  - authorization_code
  - refresh_token
  how_to_obtain: Obtain the authorization URL, redirect the user to Shippingbo authorization page, receive a code query parameter, then exchange the code for an access token and refresh token via POST to https://oauth.shippingbo.com/oauth/token. Use the refresh token to obtain new access tokens when needed.
  name: OAuth2
  type: oauth2
- evidence: Each request made to your label generation webservice will include an Authorization header using a custom HMAC-based scheme, which you may read to authenticate our requests.
  header: Authorization
  how_to_obtain: Compute HMAC_SHA256 using the application secret (available in the Shippingbo Developer Dashboard) and the HTTP request body, then include it in the Authorization header as "X-Shippingbo-Hmac-SHA256 <computed_hmac>".
  location: header
  name: X-Shippingbo-Hmac-SHA256
  type: hmac
slug: shippingbo-authentication
source_filename: shippingbo-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.shippingbo.com/docs/api/eq2qnbmjnwg4y-authentication-with-oauth
source_yaml: "generated: '2026-12-12'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.shippingbo.com/docs/api/eq2qnbmjnwg4y-authentication-with-oauth\nsources:\n- https://developer.shippingbo.com/docs/api/eq2qnbmjnwg4y-authentication-with-oauth\n- https://developer.shippingbo.com/docs/api/x0dhn76sky84t-authentication-api\n- https://developer.shippingbo.com/docs/label-api/branches/external-api/dsh0zucfu3m5y-request-authentication\n- https://developer.shippingbo.com/docs/label-api/branches/external-api/510jkz7290693-accepting-connections\ndescription: Authentication methods for Shippingbo APIs\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: Authentication with Oauth ... The Oauth2 flow with your app must look like ...\n  flows:\n  - authorization_code\n  - refresh_token\n  how_to_obtain: Obtain the authorization URL, redirect the user to Shippingbo authorization page, receive a code query parameter, then exchange\n    the code for an access\
  \ token and refresh token via POST to https://oauth.shippingbo.com/oauth/token. Use the refresh token to obtain new access\n    tokens when needed.\n- type: hmac\n  name: X-Shippingbo-Hmac-SHA256\n  evidence: Each request made to your label generation webservice will include an Authorization header using a custom HMAC-based scheme, which\n    you may read to authenticate our requests.\n  location: header\n  header: Authorization\n  how_to_obtain: Compute HMAC_SHA256 using the application secret (available in the Shippingbo Developer Dashboard) and the HTTP request body,\n    then include it in the Authorization header as \"X-Shippingbo-Hmac-SHA256 <computed_hmac>\".\ndocs: https://developer.shippingbo.com/docs/api/eq2qnbmjnwg4y-authentication-with-oauth\n"
source_yaml_url: https://artifacts.apis.io/shippingbo/authentication/shippingbo-authentication.yml
summary_line: 2 schemes
tags:
- Shipping
- Logistics
- E-Commerce
- Order Management
- Warehouse Management
- Transport Management
- OMS
- WMS
- TMS
- Multi-Carrier
- Fulfillment
- 3PL
- Marketplace
- Webhook
- OAuth
- Software-as-a-Service
- France
- French Tech
- Authentication
---
