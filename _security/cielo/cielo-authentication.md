---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cielo-openapi-generated.yml
  format: yaml
  label: Cielo API
  slug: cielo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cielo/openapi/_ae-authored/cielo-openapi-generated.yml
auth_types: []
description: Cielo uses HTTP Basic authentication to obtain an OAuth2 access token via the client‑credentials flow.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Cielo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cielo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Cielo
provider_slug: cielo
scheme_count: 1
schemes:
- evidence: Endpoint para criar um access token
  how_to_obtain: Provide the Client ID and Client Secret (issued by Cielo) using HTTP Basic authentication (Authorization header) when calling the token endpoint.
  name: basicAuth
  token_url: https://api2.cielo.com.br/sandbox/v2/oauth/access-token
  type: http-basic
slug: cielo-authentication
source_filename: cielo-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.cielo.com.br/conectores/docs/autentica%C3%A7%C3%A3o-oauth.md
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.cielo.com.br/conectores/docs/autentica%C3%A7%C3%A3o-oauth.md\nsources:\n- https://docs.cielo.com.br/conectores/docs/autentica%C3%A7%C3%A3o-oauth.md\n- https://docs.cielo.com.br/conectores/docs/autentica%C3%A7%C3%A3o-oauth-adobe.md\n- https://docs.cielo.com.br/conectores/docs/autentica%C3%A7%C3%A3o-oauth-woocommerce.md\n- https://docs.cielo.com.br/pix-can-cbk/reference/criar-access-token.md\ndescription: Cielo uses HTTP Basic authentication to obtain an OAuth2 access token via the client‑credentials flow.\nschemes:\n- type: http-basic\n  name: basicAuth\n  evidence: Endpoint para criar um access token\n  token_url: https://api2.cielo.com.br/sandbox/v2/oauth/access-token\n  how_to_obtain: Provide the Client ID and Client Secret (issued by Cielo) using HTTP Basic authentication (Authorization header) when calling\n    the token endpoint.\ndocs: https://docs.cielo.com.br/conectores/docs/autentica%C3%A7%C3%A3o-oauth.md\n"
source_yaml_url: https://artifacts.apis.io/cielo/authentication/cielo-authentication.yml
summary_line: 1 scheme
tags:
- Payments
- Acquiring
- Fintech
- Brazil
- Point-of-Sale
- Card Processing
---
