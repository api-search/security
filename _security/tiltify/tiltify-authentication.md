---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tiltify-auction-house-api-openapi.yml
  format: yaml
  label: Tiltify Auction House API
  slug: tiltify-auction-house-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-auction-house-api-openapi.yml
- filename: tiltify-donation-api-openapi.yml
  format: yaml
  label: Tiltify Donation API
  slug: tiltify-donation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-donation-api-openapi.yml
- filename: tiltify-legacy-relay-api-openapi.yml
  format: yaml
  label: Tiltify Legacy Relay API
  slug: tiltify-legacy-relay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-legacy-relay-api-openapi.yml
- filename: tiltify-personal-campaign-api-openapi.yml
  format: yaml
  label: Tiltify Personal Campaign API
  slug: tiltify-personal-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-personal-campaign-api-openapi.yml
- filename: tiltify-webhook-api-openapi.yml
  format: yaml
  label: Tiltify Webhook API
  slug: tiltify-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-webhook-api-openapi.yml
- filename: tiltify-campaign-api-openapi.yml
  format: yaml
  label: Tiltify Campaign API
  slug: tiltify-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-campaign-api-openapi.yml
- filename: tiltify-cause-api-openapi.yml
  format: yaml
  label: Tiltify Cause API
  slug: tiltify-cause-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-cause-api-openapi.yml
- filename: tiltify-fact-api-openapi.yml
  format: yaml
  label: Tiltify Fact API
  slug: tiltify-fact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-fact-api-openapi.yml
- filename: tiltify-fundraising-event-api-openapi.yml
  format: yaml
  label: Tiltify Fundraising Event API
  slug: tiltify-fundraising-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-fundraising-event-api-openapi.yml
- filename: tiltify-oauth-api-openapi.yml
  format: yaml
  label: Tiltify OAuth API
  slug: tiltify-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-oauth-api-openapi.yml
- filename: tiltify-team-api-openapi.yml
  format: yaml
  label: Tiltify Team API
  slug: tiltify-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-team-api-openapi.yml
- filename: tiltify-team-campaign-api-openapi.yml
  format: yaml
  label: Tiltify Team Campaign API
  slug: tiltify-team-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-team-campaign-api-openapi.yml
- filename: tiltify-user-api-openapi.yml
  format: yaml
  label: Tiltify User API
  slug: tiltify-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-user-api-openapi.yml
auth_types: []
description: Tiltify uses OAuth 2.0 for authentication.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Tiltify Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tiltify declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tiltify
provider_slug: tiltify
scheme_count: 1
schemes:
- evidence: The Tiltify API implements the OAuth 2.0 authorization protocol.
  flows:
  - client_credentials
  - authorization_code
  how_to_obtain: Create an application in the Tiltify developer portal to receive a client_id and client_secret, then request a token from the token endpoint.
  name: OAuth 2.0
  token_url: https://v5api.tiltify.com/oauth/token
  type: oauth2
slug: tiltify-authentication
source_filename: tiltify-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.tiltify.com/docs/api/authorization/oauth
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.tiltify.com/docs/api/authorization/oauth\nsources:\n- https://developers.tiltify.com/docs/api/authorization/oauth\n- https://developers.tiltify.com/docs/api/authorization/client-credentials\n- https://developers.tiltify.com/docs/api/authorization/using-access-tokens\n- https://developers.tiltify.com/docs/category/getting-started\ndescription: Tiltify uses OAuth 2.0 for authentication.\nschemes:\n- type: oauth2\n  name: OAuth 2.0\n  evidence: The Tiltify API implements the OAuth 2.0 authorization protocol.\n  flows:\n  - client_credentials\n  - authorization_code\n  token_url: https://v5api.tiltify.com/oauth/token\n  how_to_obtain: Create an application in the Tiltify developer portal to receive a client_id and client_secret, then request a token from the\n    token endpoint.\nnote: 'Access tokens are sent in the Authorization header as: Authorization: Bearer <access_token>.'\n\
  docs: https://developers.tiltify.com/docs/api/authorization/oauth\n"
source_yaml_url: https://artifacts.apis.io/tiltify/authentication/tiltify-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Fundraising
- Charity
- Non-Profit
- Live Streaming
- Donations
- Webhook
- OAuth
---
