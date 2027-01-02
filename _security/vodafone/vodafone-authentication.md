---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vodafone-openapi-generated.yml
  format: yaml
  label: Vodafone API
  slug: vodafone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vodafone/openapi/_ae-authored/vodafone-openapi-generated.yml
auth_types: []
description: Authentication methods published by Vodafone
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Vodafone Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vodafone declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Vodafone
provider_slug: vodafone
scheme_count: 2
schemes:
- evidence: Basic Authentication An authentication method where the Client Application provides its Consumer Key and Consumer Secret encoded in Base64 in the Authorization header.
  header: Authorization
  location: header
  name: Basic Authentication
  type: http-basic
- authorize_url: https://example.com/v1/bc-authorize
  evidence: To get an authorization code, make a request to the “ /bc-authorize ” endpoint.
  flows:
  - authorization_code
  name: Three-Legged OAuth Flow
  token_url: https://example.com/openIDConnectCIBA/v1/token
  type: oauth2
slug: vodafone-authentication
source_filename: vodafone-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.vodafone.com/docs/authentication-authorization
source_yaml: "generated: '2026-12-13'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.vodafone.com/docs/authentication-authorization\nsources:\n- https://developer.vodafone.com/docs/authentication-authorization\n- https://developer.vodafone.com/docs/basic-authentication\n- https://developer.vodafone.com/docs/oauth-20-authentication\n- https://developer.vodafone.com/docs/three-legged-oauth-flow\ndescription: Authentication methods published by Vodafone\nschemes:\n- type: http-basic\n  name: Basic Authentication\n  evidence: Basic Authentication An authentication method where the Client Application provides its Consumer Key and Consumer Secret encoded in\n    Base64 in the Authorization header.\n  location: header\n  header: Authorization\n- type: oauth2\n  name: Three-Legged OAuth Flow\n  evidence: To get an authorization code, make a request to the “ /bc-authorize ” endpoint.\n  flows:\n  - authorization_code\n  token_url: https://example.com/openIDConnectCIBA/v1/token\n\
  \  authorize_url: https://example.com/v1/bc-authorize\ndocs: https://developer.vodafone.com/docs/authentication-authorization\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/vodafone/authentication/vodafone-authentication.yml
summary_line: 2 schemes
tags:
- Telecommunications
- Mobile Network Operator
- 5G
- 4G
- Connectivity
- Broadband
- IoT
- Open Gateway
- CAMARA
- Network APIs
- Identity
- SIM Swap
- Number Verification
- Quality on Demand
- Quality of Service
- Roaming
- SMS
- Messaging
- Analytics
- Footfall
- Location
- Vodafone Business
- M-PESA
- Mobile Financial Services
- Enterprise
- Europe
- Africa
- United Kingdom
---
