---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vunetsystems-openapi-generated.yml
  format: yaml
  label: VuNet Systems API
  slug: vunetsystems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vunetsystems/openapi/_ae-authored/vunetsystems-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: VuNet Systems Authentication
name_suffix: Authentication
oauth_flows: []
overview: VuNet Systems declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: VuNet Systems
provider_slug: vunetsystems
scheme_count: 2
schemes:
- description: '"A supported application or agent sends the API key as a Bearer token when calling a vuSmartMaps API." Keys are owned by a Service Account and inherit its Roles and Data Access Role.'
  docs: https://learn.vunetsystems.com/docs/user-guide/platform-guide/account-mgmt/identity-and-access/api-keys/
  expiry: configurable expiry date/time
  key_format: vun_<40 hexadecimal characters>
  key_length: 44
  key_prefix: vun_
  lifecycle_states:
  - Active
  - Rotating
  - Expired
  - Revoked
  name: service-account-api-key
  revocation: Revocation cannot be reversed.
  rotation: Scheduled Rotation with a configurable grace period during which previous and replacement credentials can remain valid; only one rotation active per key.
  scheme: bearer
  secret_display: shown only at creation or rotation; afterwards only a display-safe prefix (e.g. vun_f26ce0a4) is visible
  type: http
- description: API Identities issue tokens for the embedded Grafana HTTP API; "A token acts as an alternative to a password and inherits the role and permissions assigned to the API Identity" (Viewer, Editor or Admin). Tokens may have no expiration or a selected expiration date. The docs do not state the header format beyond Grafana's API.
  docs: https://learn.vunetsystems.com/docs/user-guide/platform-guide/platform-settings/api-identities/
  name: api-identity-token
  scheme: bearer
  type: http
slug: vunetsystems-authentication
source_filename: vunetsystems-authentication.yml
source_heading: Authentication Profile
source_url: https://learn.vunetsystems.com/docs/user-guide/platform-guide/account-mgmt/identity-and-access/api-keys/
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://learn.vunetsystems.com/docs/user-guide/platform-guide/account-mgmt/identity-and-access/api-keys/\ndocs: https://learn.vunetsystems.com/docs/user-guide/platform-guide/account-mgmt/identity-and-access/api-keys/\nsources:\n- https://learn.vunetsystems.com/docs/user-guide/platform-guide/account-mgmt/identity-and-access/api-keys/\n- https://learn.vunetsystems.com/docs/user-guide/platform-guide/platform-settings/api-identities/\nschemes:\n- name: service-account-api-key\n  type: http\n  scheme: bearer\n  description: '\"A supported application or agent sends the API key as a Bearer token when calling a vuSmartMaps API.\" Keys are owned by a Service Account and inherit its Roles and Data Access Role.' \n  key_format: vun_<40 hexadecimal characters>\n  key_prefix: vun_\n  key_length: 44\n  lifecycle_states: [Active, Rotating, Expired, Revoked]\n  rotation: Scheduled Rotation with a configurable grace period during which previous\
  \ and replacement credentials can remain valid; only one rotation active per key.\n  expiry: configurable expiry date/time\n  revocation: \"Revocation cannot be reversed.\"\n  secret_display: shown only at creation or rotation; afterwards only a display-safe prefix (e.g. vun_f26ce0a4) is visible\n  docs: https://learn.vunetsystems.com/docs/user-guide/platform-guide/account-mgmt/identity-and-access/api-keys/\n- name: api-identity-token\n  type: http\n  scheme: bearer\n  description: >-\n    API Identities issue tokens for the embedded Grafana HTTP API; \"A token acts as an alternative to a password and inherits the role and permissions assigned to the API Identity\" (Viewer, Editor or Admin).\n    Tokens may have no expiration or a selected expiration date. The docs do not state the header format beyond Grafana's API.\n  docs: https://learn.vunetsystems.com/docs/user-guide/platform-guide/platform-settings/api-identities/\nhuman_auth: Username/password or configured SSO (user federation);\
  \ \"API keys cannot be used on the vuSmartMaps login page\".\nnote: vuSmartMaps is deployed per customer; there is no public base URL. No OAuth flow is documented for API callers.\n"
source_yaml_url: https://artifacts.apis.io/vunetsystems/authentication/vunetsystems-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Observability
- AIOps
- Monitoring
- Log Analytics
- Banking
- Payments
- Fintech
---
