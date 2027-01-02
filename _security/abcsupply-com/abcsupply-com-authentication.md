---
anonymous_access: false
api_key_in: []
api_specs:
- filename: abcsupply-com-openapi-generated.yml
  format: yaml
  label: ABC Supply Partner API
  slug: abcsupply-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abcsupply-com/openapi/_ae-authored/abcsupply-com-openapi-generated.yml
auth_types:
- oauth2
description: 'ABC APIs use OAuth 2.0 (Okta authorization server) for authorization; calls carry the header Authorization: Bearer <TOKEN>.'
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: ABC Supply Authentication
name_suffix: Authentication
oauth_flows: []
overview: ABC Supply secures its APIs with oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ABC Supply
provider_slug: abcsupply-com
scheme_count: 4
schemes:
- authorization_url: https://auth.partners.abcsupply.com/oauth2/ausvvp0xuwGKLenYy357/v1/authorize
  client_auth: 'Authorization: Basic {Base64(clientId:clientSecret)}'
  evidence: The authorization code flow is required when your application is taking actions on behalf of an ABC Supply customer.
  flows:
  - authorization_code
  name: Authorization Code Flow
  refresh: offline_access scope returns a refresh token
  token_url: https://auth.partners.abcsupply.com/oauth2/ausvvp0xuwGKLenYy357/v1/token
  type: oauth2
- authorization_url: https://auth.partners.abcsupply.com/oauth2/ausvvp0xuwGKLenYy357/v1/authorize
  flows:
  - authorization_code
  name: Authorization Code Flow with PKCE
  pkce: S256
  token_url: https://auth.partners.abcsupply.com/oauth2/ausvvp0xuwGKLenYy357/v1/token
  type: oauth2
- flows:
  - client_credentials
  name: Client Credentials for Third-Party Aggregators
  token_url: https://auth.partners.abcsupply.com/oauth2/ausvvp0xuwGKLenYy357/v1/token
  type: oauth2
- evidence: Individual Business integrations use the Client Credential authorization method.
  flows:
  - client_credentials
  how_to_obtain: Credentials are issued through the ABC Supply Partner Developer Portal (https://partners-developer.abcsupply.com/).
  name: Client Credential (Individual Business)
  type: oauth2
slug: abcsupply-com-authentication
source_filename: abcsupply-com-authentication.yml
source_heading: Authentication Profile
source_url: https://apidocs.abcsupply.com/authorization-methods/
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://apidocs.abcsupply.com/authorization-methods/\nsources:\n- https://apidocs.abcsupply.com/authorization-methods/\n- https://apidocs.abcsupply.com/getting-started/\n- https://apidocs.abcsupply.com/third-party-aggregator-integration-track/\n- https://auth.partners.abcsupply.com/oauth2/ausvvp0xuwGKLenYy357/.well-known/oauth-authorization-server\ndescription: \"ABC APIs use OAuth 2.0 (Okta authorization server) for authorization; calls carry the header Authorization: Bearer <TOKEN>.\"\ndocs: https://apidocs.abcsupply.com/authorization-methods/\nschemes:\n- type: oauth2\n  name: Authorization Code Flow\n  evidence: The authorization code flow is required when your application is taking actions on behalf of an ABC Supply customer.\n  flows: [authorization_code]\n  authorization_url: https://auth.partners.abcsupply.com/oauth2/ausvvp0xuwGKLenYy357/v1/authorize\n  token_url: https://auth.partners.abcsupply.com/oauth2/ausvvp0xuwGKLenYy357/v1/token\n\
  \  client_auth: 'Authorization: Basic {Base64(clientId:clientSecret)}'\n  refresh: offline_access scope returns a refresh token\n- type: oauth2\n  name: Authorization Code Flow with PKCE\n  flows: [authorization_code]\n  pkce: S256\n  authorization_url: https://auth.partners.abcsupply.com/oauth2/ausvvp0xuwGKLenYy357/v1/authorize\n  token_url: https://auth.partners.abcsupply.com/oauth2/ausvvp0xuwGKLenYy357/v1/token\n- type: oauth2\n  name: Client Credentials for Third-Party Aggregators\n  flows: [client_credentials]\n  token_url: https://auth.partners.abcsupply.com/oauth2/ausvvp0xuwGKLenYy357/v1/token\n- type: oauth2\n  name: Client Credential (Individual Business)\n  evidence: Individual Business integrations use the Client Credential authorization method.\n  flows: [client_credentials]\n  how_to_obtain: Credentials are issued through the ABC Supply Partner Developer Portal (https://partners-developer.abcsupply.com/).\nenvironments:\n  sandbox_authorization_server: https://sandbox.auth.partners.abcsupply.com/oauth2/aus1vp07knpuqf6Xz0h8\n\
  \  production_authorization_server: https://auth.partners.abcsupply.com/oauth2/ausvvp0xuwGKLenYy357\nscopes_ref: scopes/abcsupply-com-scopes.yml\n"
source_yaml_url: https://artifacts.apis.io/abcsupply-com/authentication/abcsupply-com-authentication.yml
summary_line: oauth2 · 4 schemes
tags:
- Roofing
- Siding
- Building Materials
- Renewable Energy
- Distribution
- Ordering
- Pricing
- Product Catalog
- Webhooks
- Invoices
- B2B
---
