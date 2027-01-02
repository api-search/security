---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: parcellab-events-api-openapi.yml
  format: yaml
  label: parcelLab Events API
  slug: parcellab-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-events-api-openapi.yml
- filename: parcellab-place-info-api-openapi.yml
  format: yaml
  label: parcelLab Place Info API
  slug: parcellab-place-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-place-info-api-openapi.yml
- filename: parcellab-promise-api-openapi.yml
  format: yaml
  label: parcelLab Promise API
  slug: parcellab-promise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-promise-api-openapi.yml
- filename: parcellab-agents-api-openapi.yml
  format: yaml
  label: parcelLab Agents API
  slug: parcellab-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-agents-api-openapi.yml
- filename: parcellab-apps-api-openapi.yml
  format: yaml
  label: parcelLab Apps API
  slug: parcellab-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-apps-api-openapi.yml
- filename: parcellab-campaign-api-openapi.yml
  format: yaml
  label: parcelLab Campaign API
  slug: parcellab-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-campaign-api-openapi.yml
- filename: parcellab-customer-portals-api-openapi.yml
  format: yaml
  label: parcelLab Customer Portals API
  slug: parcellab-customer-portals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-customer-portals-api-openapi.yml
- filename: parcellab-order-api-openapi.yml
  format: yaml
  label: parcelLab Order API
  slug: parcellab-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-order-api-openapi.yml
- filename: parcellab-order-status-page-theme-api-openapi.yml
  format: yaml
  label: parcelLab Order Status Page Theme API
  slug: parcellab-order-status-page-theme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-order-status-page-theme-api-openapi.yml
- filename: parcellab-return-configuration-set-api-openapi.yml
  format: yaml
  label: parcelLab Return Configuration Set API
  slug: parcellab-return-configuration-set-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-return-configuration-set-api-openapi.yml
- filename: parcellab-return-registration-api-openapi.yml
  format: yaml
  label: parcelLab Return Registration API
  slug: parcellab-return-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-return-registration-api-openapi.yml
- filename: parcellab-size-recommender-api-openapi.yml
  format: yaml
  label: parcelLab Size Recommender API
  slug: parcellab-size-recommender-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-size-recommender-api-openapi.yml
- filename: parcellab-survey-api-openapi.yml
  format: yaml
  label: parcelLab Survey API
  slug: parcellab-survey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-survey-api-openapi.yml
- filename: parcellab-theme-api-openapi.yml
  format: yaml
  label: parcelLab Theme API
  slug: parcellab-theme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-theme-api-openapi.yml
- filename: parcellab-translation-api-openapi.yml
  format: yaml
  label: parcelLab Translation API
  slug: parcellab-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-translation-api-openapi.yml
- filename: parcellab-voucher-api-openapi.yml
  format: yaml
  label: parcelLab Voucher API
  slug: parcellab-voucher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-voucher-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: parcelLab Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: parcelLab secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: parcelLab
provider_slug: parcellab
scheme_count: 3
schemes:
- applies_to: REST API v4
  description: 'Send `Authorization: Parcellab-API-Token <encoded-token>`.


    `<encoded-token>` = `base64(account_id:token)` as provided in the portal.'
  format: Parcellab-API-Token <base64(account_id:token)>
  in: header
  name: HeaderToken
  parameter: Authorization
  scopes:
  - read
  - write
  - track:read
  - track:write
  - returns:read
  - returns:write
  sources:
  - openapi/_original/parcellab-v4-openapi.json
  - https://docs.parcellab.com/docs/developers/getting-started/authentication
  type: apiKey
- applies_to: REST API v4
  bearer_format: JWT
  description: 'Unbound access tokens use Authorization: Bearer <token>. DPoP-bound tokens use Authorization: DPoP <token> and a DPoP proof header signed with the bound key for each request. Supported proof algorithms: ES256 and RS256.'
  name: OAuth2Authentication
  note: Used with a separately provisioned OAuth or JWT flow. An API token is not interchangeable with a Bearer token.
  proof_of_possession:
    algorithms:
    - ES256
    - RS256
    type: DPoP
  scheme: bearer
  sources:
  - openapi/_original/parcellab-v4-openapi.json
  - https://docs.parcellab.com/docs/developers/getting-started/authentication
  type: http
- applies_to: Hosted MCP servers (agents.parcellab.com)
  dynamic_client_registration: https://agents.parcellab.com/register
  flows:
  - authorizationUrl: https://agents.parcellab.com/authorize
    flow: authorizationCode
    refresh: true
    tokenUrl: https://agents.parcellab.com/token
  name: McpOAuth
  pkce: S256
  sources:
  - well-known/parcellab-agents-oauth-authorization-server.json
  - well-known/parcellab-agents-oauth-protected-resource.json
  - https://docs.parcellab.com/docs/developers/agents/mcp-server
  type: oauth2
slug: parcellab-authentication
source_filename: parcellab-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.parcellab.com/docs/developers/getting-started/authentication\n- https://docs.parcellab.com/docs/developers/agents/mcp-server\n- https://product-api.parcellab.com/v4/openapi/?format=json\n- https://agents.parcellab.com/.well-known/oauth-protected-resource\ndocs: https://docs.parcellab.com/docs/developers/getting-started/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  http_schemes:\n  - bearer\n  oauth2_flows:\n  - authorizationCode\n  description: The v4 REST API, including the Order and Agents APIs, accepts either a parcelLab API token or an OAuth bearer token (JWT, optionally\n    DPoP-bound). The hosted MCP servers use OAuth 2.1 only and do not accept API tokens.\nschemes:\n- name: HeaderToken\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: Parcellab-API-Token <base64(account_id:token)>\n  applies_to: REST API v4\n  description: 'Send\
  \ `Authorization: Parcellab-API-Token <encoded-token>`.\n\n\n    `<encoded-token>` = `base64(account_id:token)` as provided in the portal.'\n  scopes:\n  - read\n  - write\n  - track:read\n  - track:write\n  - returns:read\n  - returns:write\n  sources:\n  - openapi/_original/parcellab-v4-openapi.json\n  - https://docs.parcellab.com/docs/developers/getting-started/authentication\n- name: OAuth2Authentication\n  type: http\n  scheme: bearer\n  bearer_format: JWT\n  applies_to: REST API v4\n  description: 'Unbound access tokens use Authorization: Bearer <token>. DPoP-bound tokens use Authorization: DPoP <token> and a DPoP proof header\n    signed with the bound key for each request. Supported proof algorithms: ES256 and RS256.'\n  proof_of_possession:\n    type: DPoP\n    algorithms:\n    - ES256\n    - RS256\n  note: Used with a separately provisioned OAuth or JWT flow. An API token is not interchangeable with a Bearer token.\n  sources:\n  - openapi/_original/parcellab-v4-openapi.json\n\
  \  - https://docs.parcellab.com/docs/developers/getting-started/authentication\n- name: McpOAuth\n  type: oauth2\n  applies_to: Hosted MCP servers (agents.parcellab.com)\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://agents.parcellab.com/authorize\n    tokenUrl: https://agents.parcellab.com/token\n    refresh: true\n  pkce: S256\n  dynamic_client_registration: https://agents.parcellab.com/register\n  sources:\n  - well-known/parcellab-agents-oauth-authorization-server.json\n  - well-known/parcellab-agents-oauth-protected-resource.json\n  - https://docs.parcellab.com/docs/developers/agents/mcp-server\noperations:\n  api_token_or_bearer: every operation the contract marks as secured\n  anonymous_access_optional:\n  - promise_prediction_predict_retrieve\n  - returns_return_registrations_lookup_order_create\n  - track_orders_info_retrieve\n  - track_orders_info_widget_retrieve\n  no_security_declared:\n  - apps_deployments_render_create\n  - campaign_evaluate_retrieve\n\
  \  - campaign_redirect_retrieve\n  - customer_portals_retrieve\n  - size_recommender_articles_retrieve\n  - size_recommender_recommendation_retrieve\n  - size_recommender_recommendation_by_article_retrieve\n  - survey_survey_retrieve\n  - survey_survey_answer_retrieve\n  - survey_survey_answer_create\n  - survey_survey_themes_retrieve\n  - track_orders_tracking_updates_create\n  documented_exceptions: The authentication guide says campaign_evaluate_retrieve, campaign_redirect_retrieve and returns_return_registrations_lookup_order_create\n    accept requests without an API token.\n"
source_yaml_url: https://artifacts.apis.io/parcellab/authentication/parcellab-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Post-Purchase
- E-Commerce
- Tracking
- Returns
- Shipping
- Delivery
- Customer Experience
- Logistics
- Communications
- Germany
---
