---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tryadonis-com-billing-api-openapi.yml
  format: yaml
  label: Adonis Billing API
  slug: adonis-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryadonis-com/openapi/tryadonis-com-billing-api-openapi.yml
- filename: tryadonis-com-eligibility-api-openapi.yml
  format: yaml
  label: Adonis Eligibility API
  slug: adonis-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryadonis-com/openapi/tryadonis-com-eligibility-api-openapi.yml
- filename: tryadonis-com-payers-api-openapi.yml
  format: yaml
  label: Adonis Payers API
  slug: tryadonis-com-payers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryadonis-com/openapi/tryadonis-com-payers-api-openapi.yml
auth_types: []
description: Adonis utilizes OAuth, the industry-standard authentication protocol for API access.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Adonis Authentication
name_suffix: Authentication
oauth_flows: []
overview: Adonis declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Adonis
provider_slug: tryadonis-com
scheme_count: 1
schemes:
- evidence: Adonis utilizes OAuth, the industry-standard authentication protocol for API access.
  flows:
  - client_credentials
  grant_type: client_credentials
  header: 'Authorization: Bearer <token>'
  how_to_obtain: Retrieve your client_id and client_secret from Adonis and exchange them at the token endpoint.
  name: OAuth2 Client Credentials
  sandbox_audience: sandbox_api
  tls: All API endpoints enforce TLS encryption.
  token_lifetime:
    production: 1 hour
    sandbox: 24 hours
  token_url: https://auth.adonis.io/oauth/token
  type: oauth2
slug: tryadonis-com-authentication
source_filename: tryadonis-com-authentication.yml
source_heading: Authentication Profile
source_url: https://apidocs.tryadonis.com/docs/adonis-billing-api/j7bb3eull1y7x-authentication
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://apidocs.tryadonis.com/docs/adonis-billing-api/j7bb3eull1y7x-authentication\nsources:\n- https://apidocs.tryadonis.com/docs/adonis-billing-api/j7bb3eull1y7x-authentication\n- https://apidocs.tryadonis.com/docs/adonis-eligibility-api/ku2x4y2j00f5o-authentication\ndescription: Adonis utilizes OAuth, the industry-standard authentication protocol for API access.\nschemes:\n- type: oauth2\n  name: OAuth2 Client Credentials\n  evidence: Adonis utilizes OAuth, the industry-standard authentication protocol for API access.\n  flows:\n  - client_credentials\n  token_url: https://auth.adonis.io/oauth/token\n  how_to_obtain: Retrieve your client_id and client_secret from Adonis and exchange them at the token endpoint.\n  grant_type: client_credentials\n  header: 'Authorization: Bearer <token>'\n  token_lifetime:\n    production: 1 hour\n    sandbox: 24 hours\n  sandbox_audience: sandbox_api\n\
  \  tls: All API endpoints enforce TLS encryption.\nnote: 'Bearer token is sent via HTTP header Authorization: Bearer <token>. The published OpenAPI documents declare no securitySchemes; the OAuth2 scheme\n  is documented on the Authentication pages and added in our overlay. No OAuth scopes are documented.'\ndocs: https://apidocs.tryadonis.com/docs/adonis-billing-api/j7bb3eull1y7x-authentication\n"
source_yaml_url: https://artifacts.apis.io/tryadonis-com/authentication/tryadonis-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Healthcare
- Revenue Cycle Management
- Medical Billing
- Insurance Eligibility
- Claims
- Remittances
- Webhook
- Artificial Intelligence
---
