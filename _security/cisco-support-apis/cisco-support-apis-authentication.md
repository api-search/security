---
anonymous_access: false
api_key_in: []
auth_types: []
description: Every Cisco Support API request is authenticated with an OAuth 2.0 client credentials bearer token minted at Cisco Common Identity (id.cisco.com). There is no API-key or basic-auth path, and no end-user authorization step — the token carries the identity, role and customer-data permissions of the API user who registered the application in the Cisco API Console. Captured from Cisco's own authentication and application-registration pages, and cross-checked against the live authorization-server metadata saved in well-known/.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Cisco Support APIs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cisco Support APIs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Cisco Support APIs
provider_slug: cisco-support-apis
scheme_count: 1
schemes:
- applied_to: All operations on all eight Support APIs.
  flow: clientCredentials
  id: cisco_oauth2_client_credentials
  refresh: No refresh token. The client repeats the client_credentials request to mint a new access token before or after expiry.
  request_header: 'Authorization: Bearer <access_token>'
  scopes_required: None. The Support APIs do not document per-API OAuth scopes. Which of the eight APIs an application may call is selected at registration time in the Cisco API Console and bound to the client_id, not requested per token.
  token_endpoint: https://id.cisco.com/oauth2/default/v1/token
  token_lifetime_seconds: 3599
  token_request:
    content_type: application/x-www-form-urlencoded
    method: POST
    parameters:
    - grant_type=client_credentials
    - client_id=<application Client ID>
    - client_secret=<application Client Secret>
  token_response_fields:
  - access_token
  - token_type
  - expires_in
  token_type: Bearer
  type: oauth2
slug: cisco-support-apis-authentication
source_filename: cisco-support-apis-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-08-19'\nmethod: searched\nsource: https://developer.cisco.com/docs/support-apis/authentication/\ndocs: https://developer.cisco.com/docs/support-apis/authentication/\ndescription: Every Cisco Support API request is authenticated with an OAuth 2.0 client credentials bearer token\n  minted at Cisco Common Identity (id.cisco.com). There is no API-key or basic-auth path, and no end-user authorization\n  step — the token carries the identity, role and customer-data permissions of the API user who registered the application\n  in the Cisco API Console. Captured from Cisco's own authentication and application-registration pages, and cross-checked\n  against the live authorization-server metadata saved in well-known/.\nbase_hosts:\n- https://apix.cisco.com\n- https://api.cisco.com\nsecurity_schemes: &id001\n- id: cisco_oauth2_client_credentials\n  type: oauth2\n  flow: clientCredentials\n  token_endpoint: https://id.cisco.com/oauth2/default/v1/token\n  token_request:\n\
  \    method: POST\n    content_type: application/x-www-form-urlencoded\n    parameters:\n    - grant_type=client_credentials\n    - client_id=<application Client ID>\n    - client_secret=<application Client Secret>\n  token_response_fields:\n  - access_token\n  - token_type\n  - expires_in\n  token_type: Bearer\n  token_lifetime_seconds: 3599\n  refresh: No refresh token. The client repeats the client_credentials request to mint a new access token before\n    or after expiry.\n  request_header: 'Authorization: Bearer <access_token>'\n  scopes_required: None. The Support APIs do not document per-API OAuth scopes. Which of the eight APIs an application\n    may call is selected at registration time in the Cisco API Console and bound to the client_id, not requested\n    per token.\n  applied_to: All operations on all eight Support APIs.\nauthorization_server:\n  issuer: https://id.cisco.com/oauth2/default\n  metadata: well-known/cisco-support-apis-openid-configuration.json\n  metadata_url:\
  \ https://id.cisco.com/oauth2/default/.well-known/openid-configuration\n  metadata_status: 200\n  authorization_endpoint: https://id.cisco.com/oauth2/default/v1/authorize\n  token_endpoint: https://id.cisco.com/oauth2/default/v1/token\n  jwks_uri: https://id.cisco.com/oauth2/default/v1/keys\n  grant_types_supported_includes_client_credentials: true\n  platform: Okta (Cisco Common Identity)\ncredential_issuance:\n  console: https://apiconsole.cisco.com/\n  docs: https://developer.cisco.com/docs/support-apis/application-registration/\n  steps:\n  - Log in to the Cisco API Console.\n  - Select the \"My Apps & Keys\" tab and click \"Register a New App\".\n  - Under OAuth2.0 Credentials select \"Client Credentials\" (only).\n  - Select which Support APIs the application should have access to.\n  - Accept the terms of service and register; the Client ID/Secret are emailed and shown in the console.\n  secret_rotation: Client ID/Secret do not expire. They can be revoked and regenerated by the\
  \ API user in the API\n    Console if compromised.\nentitlement_gate:\n  required: true\n  docs: https://developer.cisco.com/docs/support-apis/user-onboarding-process/\n  detail: Support APIs are available only to Cisco Smart Net Total Care (SNTC) customers and Cisco Partner Support\n    Service (PSS) partners. A customer user is onboarded by their organization's SNTC Delegated Administrator through\n    the Cisco Services Access Management tool; a partner user requests access through the Cisco Partner Support\n    Service community and must supply a PSS contract number. Cisco documents the partner path as taking up to 48\n    hours.\n  consequence: An unentitled caller cannot obtain a working token. Live unauthenticated probes return HTTP 403 with\n    X-Mashery-Error-Code ERR_403_NOT_AUTHORIZED (apix.cisco.com) or ERR_403_DEVELOPER_INACTIVE (api.cisco.com).\nobserved:\n- url: https://apix.cisco.com/sn2info/v2/coverage/status/serial_numbers/FOC10220LK9\n  status: 403\n  x_mashery_error_code:\
  \ ERR_403_NOT_AUTHORIZED\n  body: Authorization Header is either empty or not found in request\n- url: https://api.cisco.com/sn2info/v2/coverage/status/serial_numbers/FOC10220LK9\n  status: 403\n  x_mashery_error_code: ERR_403_DEVELOPER_INACTIVE\nknown_drift:\n- what: Token endpoint moved\n  detail: Cisco's own published Postman environment (CiscoDevNet/Cisco_Support_API_Postman, last pushed 2020-08-07)\n    still sets authServer=cloudsso.cisco.com and posts to /as/token.oauth2. That host no longer serves OIDC discovery\n    (404) and the current documentation names https://id.cisco.com/oauth2/default/v1/token.\n- what: API host moved\n  detail: The same Postman environment sets apiServer=api.cisco.com while the current documentation examples all\n    use apix.cisco.com. Both hosts are live Mashery gateways but return different unauthenticated error codes.\nschemes: *id001\n"
source_yaml_url: https://artifacts.apis.io/cisco-support-apis/authentication/cisco-support-apis-authentication.yml
summary_line: 1 scheme
tags:
- Support
- Lifecycle
- Asset Management
- Entitlements
- Enterprise
- Networking
- End of Life
- Defects
- Case Management
- Software Distribution
- RMA
- Smart Net Total Care
---
