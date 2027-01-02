---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rappi-openapi-generated.yml
  format: yaml
  label: Rappi API
  slug: rappi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rappi/openapi/_ae-authored/rappi-openapi-generated.yml
auth_types: []
description: Authentication methods for Rappi Public API and Self‑Onboarding
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Rappi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rappi declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Rappi
provider_slug: rappi
scheme_count: 3
schemes:
- evidence: Rappi uses OAuth 2.0 as the authentication method for secure API requests to the Rappi Public API.
  flows:
  - client_credentials
  how_to_obtain: 'Obtain a client_id and client_secret from Rappi (granted during integration setup). Send a POST request with JSON body { "client_id": "{{your_client_id}}", "client_secret": "{{your_client_secret}}" } to the token URL to receive an access_token.'
  name: Client Credentials (Public API)
  token_url: https://{NEW_DOMAIN}/restaurants/auth/v1/token/login/integrations/
  type: oauth2
- evidence: Rappi uses OAuth 2.0 as the authentication method for secure API requests to the Rappi Public API.
  flows:
  - client_credentials
  how_to_obtain: 'Obtain a client_id and client_secret from Rappi (granted during integration setup). Send a POST request with JSON body { "client_id": "{{your_client_id}}", "client_secret": "{{your_client_secret}}" } to the token URL to receive an access_token.'
  name: Client Credentials (Utils services)
  token_url: https://{NEW_DOMAIN}/restaurants/auth/v1/token/login/utils/
  type: oauth2
- authorize_url: https://login.partners.rappi.com/authorize
  evidence: To access a merchant's stores, your application must redirect the merchant through Rappi's OAuth2 Authorization Code + PKCE flow on Portal Partners.
  flows:
  - authorization_code
  how_to_obtain: Register your client_id and redirect_uri in the Self‑Onboarding module. Redirect the merchant to the authorize URL with PKCE parameters to obtain an authorization code, then exchange the code at the token URL (no client_secret required) to receive an id_token (merchant JWT).
  name: Authorization Code + PKCE (Merchant token)
  scopes:
  - openid
  - profile
  - email
  token_url: https://login.partners.rappi.com/oauth/token
  type: oauth2
slug: rappi-authentication
source_filename: rappi-authentication.yml
source_heading: Authentication Profile
source_url: https://dev-portal.rappi.com/en/authentication-process/
source_yaml: "generated: '2026-12-12'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://dev-portal.rappi.com/en/authentication-process/\nsources:\n- https://dev-portal.rappi.com/en/authentication-process/\n- https://dev-portal.rappi.com/en/getting-started/\n- https://dev-portal.rappi.com/en/getting-started/#country-domains\n- https://dev-portal.rappi.com/en/self-onboarding/\ndescription: Authentication methods for Rappi Public API and Self‑Onboarding\nschemes:\n- type: oauth2\n  name: Client Credentials (Public API)\n  evidence: Rappi uses OAuth 2.0 as the authentication method for secure API requests to the Rappi Public API.\n  flows:\n  - client_credentials\n  token_url: https://{NEW_DOMAIN}/restaurants/auth/v1/token/login/integrations/\n  how_to_obtain: 'Obtain a client_id and client_secret from Rappi (granted during integration setup). Send a POST request with JSON body { \"client_id\":\n    \"{{your_client_id}}\", \"client_secret\": \"{{your_client_secret}}\"\
  \ } to the token URL to receive an access_token.'\n- type: oauth2\n  name: Client Credentials (Utils services)\n  evidence: Rappi uses OAuth 2.0 as the authentication method for secure API requests to the Rappi Public API.\n  flows:\n  - client_credentials\n  token_url: https://{NEW_DOMAIN}/restaurants/auth/v1/token/login/utils/\n  how_to_obtain: 'Obtain a client_id and client_secret from Rappi (granted during integration setup). Send a POST request with JSON body { \"client_id\":\n    \"{{your_client_id}}\", \"client_secret\": \"{{your_client_secret}}\" } to the token URL to receive an access_token.'\n- type: oauth2\n  name: Authorization Code + PKCE (Merchant token)\n  evidence: To access a merchant's stores, your application must redirect the merchant through Rappi's OAuth2 Authorization Code + PKCE flow on\n    Portal Partners.\n  flows:\n  - authorization_code\n  token_url: https://login.partners.rappi.com/oauth/token\n  authorize_url: https://login.partners.rappi.com/authorize\n\
  \  scopes:\n  - openid\n  - profile\n  - email\n  how_to_obtain: Register your client_id and redirect_uri in the Self‑Onboarding module. Redirect the merchant to the authorize URL with PKCE\n    parameters to obtain an authorization code, then exchange the code at the token URL (no client_secret required) to receive an id_token (merchant\n    JWT).\nnote: 'All API requests to the Rappi Public API must include the access token in the custom header ''x-authorization'' with the value ''Bearer\n  {access_token}''. Self‑Onboarding requests require two headers: ''X-Authorization'' with the integrator JWT and ''Authorization-Partners'' with\n  the merchant id_token.'\ndocs: https://dev-portal.rappi.com/en/authentication-process/\n"
source_yaml_url: https://artifacts.apis.io/rappi/authentication/rappi-authentication.yml
summary_line: 3 schemes
tags:
- Delivery
- Food Delivery
- Grocery Delivery
- On-Demand
- Last Mile Delivery
- Logistics
- Super App
- Fintech
- Payments
- Marketplace
- Latin America
- Colombia
- Restaurant
---
