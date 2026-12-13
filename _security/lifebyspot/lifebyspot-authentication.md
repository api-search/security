---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lifebyspot-enrollments-api-openapi.yml
  format: yaml
  label: Enrollments
  slug: enrollments
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifebyspot/openapi/lifebyspot-enrollments-api-openapi.yml
- filename: lifebyspot-events-api-openapi.yml
  format: yaml
  label: Events
  slug: events
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifebyspot/openapi/lifebyspot-events-api-openapi.yml
- filename: lifebyspot-bearer-token-api-openapi.yml
  format: yaml
  label: Spot Insurance Bearer Token API
  slug: lifebyspot-bearer-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifebyspot/openapi/lifebyspot-bearer-token-api-openapi.yml
- filename: lifebyspot-quote-v1-api-openapi.yml
  format: yaml
  label: Spot Insurance Quote v1 API
  slug: lifebyspot-quote-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifebyspot/openapi/lifebyspot-quote-v1-api-openapi.yml
auth_types: []
description: Spot APIs require an `Authentication` header with a valid access token obtained via OpenID Connect (OIDC), specifically using the OIDC flow via client credentials.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Spot Insurance Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spot Insurance declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Spot Insurance
provider_slug: lifebyspot
scheme_count: 1
schemes:
- evidence: Spot APIs require an `Authentication` header with a valid access token obtained via OpenID Connect (OIDC), specifically using the OIDC flow via client credentials.
  flows:
  - client_credentials
  how_to_obtain: Obtain a client ID and client secret from Spot during onboarding, then POST them as JSON to the token URL to receive a Bearer access token.
  name: OAuth2 Client Credentials
  token_url: https://api.sandbox.getspot.com/api/oauth/token
  type: oauth2
slug: lifebyspot-authentication
source_filename: lifebyspot-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.getspot.com/reference/authentication.md
source_yaml: "generated: '2026-12-05'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.getspot.com/reference/authentication.md\nsources:\n- https://docs.getspot.com/reference/authentication.md\n- https://docs.getspot.com/recipes/authentication.md\n- https://docs.getspot.com/reference/authentication\n- https://docs.getspot.com/reference/fetchpartnertoken.md\ndescription: Spot APIs require an `Authentication` header with a valid access token obtained via OpenID Connect (OIDC), specifically using the\n  OIDC flow via client credentials.\nschemes:\n- type: oauth2\n  name: OAuth2 Client Credentials\n  evidence: Spot APIs require an `Authentication` header with a valid access token obtained via OpenID Connect (OIDC), specifically using the\n    OIDC flow via client credentials.\n  flows:\n  - client_credentials\n  token_url: https://api.sandbox.getspot.com/api/oauth/token\n  how_to_obtain: Obtain a client ID and client secret from Spot during onboarding, then\
  \ POST them as JSON to the token URL to receive a Bearer\n    access token.\nnote: The access token is sent in the `Authorization` header as `Bearer <access_token>`.\ndocs: https://docs.getspot.com/reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/lifebyspot/authentication/lifebyspot-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Insurance
- Embedded
- Finance
---
