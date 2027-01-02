---
anonymous_access: false
api_key_in: []
api_specs:
- filename: simplivity-com-openapi-generated.yml
  format: yaml
  label: HPE OmniStack REST API
  slug: hpe-omnistack-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplivity-com/openapi/_ae-authored/simplivity-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: SimpliVity Authentication
name_suffix: Authentication
oauth_flows: []
overview: SimpliVity declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: SimpliVity
provider_slug: simplivity-com
scheme_count: 3
schemes:
- client_authentication: HTTP Basic with username "simplivity" and a blank password (the only requests that use basic authentication)
  description: Log in with the same username/password used for svt-session-start on the Virtual Controller; the response carries access_token, token_type bearer, expires_in and scope.
  flow: password
  name: oauth2-password
  revocation: https://{virtual_controller_ip}/api/oauth/revoke
  token_lifetime: Tokens expire after 24 hours or after 10 minutes of inactivity.
  token_url: https://{virtual_controller_ip}/api/oauth/token
  type: oauth2
- description: Pass the access_token in every REST API request header.
  header: 'Authorization: Bearer [access_token]'
  name: bearer
  scheme: bearer
  type: http
- description: Documented fallback for requesting authentication by emergency grant when normal authentication is unavailable; see the emergency-grant page.
  flow: emergency grant (vendor-specific)
  name: emergency-grant
  type: oauth2
slug: simplivity-com-authentication
source_filename: simplivity-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: SimpliVity authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://developer.hpe.com/platform/hpe-simplivity/authenticating-against-hpe-omnistack-api/\ndocs: https://developer.hpe.com/platform/hpe-simplivity/authenticating-against-hpe-omnistack-api/\nschemes:\n- name: oauth2-password\n  type: oauth2\n  flow: password\n  token_url: https://{virtual_controller_ip}/api/oauth/token\n  client_authentication: HTTP Basic with username \"simplivity\" and a blank password (the only requests that use basic authentication)\n  description: Log in with the same username/password used for svt-session-start on the Virtual Controller; the response carries access_token, token_type bearer, expires_in and scope.\n  token_lifetime: Tokens expire after 24 hours or after 10 minutes of inactivity.\n  revocation: https://{virtual_controller_ip}/api/oauth/revoke\n- name: bearer\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer [access_token]'\n  description:\
  \ Pass the access_token in every REST API request header.\n- name: emergency-grant\n  type: oauth2\n  flow: emergency grant (vendor-specific)\n  description: Documented fallback for requesting authentication by emergency grant when normal authentication is unavailable; see the emergency-grant page.\nauthorization:\n  model: The privilege level of a REST API session is equivalent to the privilege level of a CLI session that uses the same credentials; a read-only user can perform GET operations but cannot perform most\n    POST/PUT/DELETE operations.\ntransport: HTTPS on port 443 with self-signed Virtual Controller certificates by default (curl -k in the docs); certificates can be imported into the local trust store.\nunauthenticated:\n- GET /api/version\nrelated_docs:\n- https://developer.hpe.com/platform/hpe-simplivity/revoke-oath-2-token/\n- https://developer.hpe.com/platform/hpe-simplivity/request-authentication-by-emergency-grant/\n"
source_yaml_url: https://artifacts.apis.io/simplivity-com/authentication/simplivity-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Hyperconverged Infrastructure
- Storage
- Backup
- Virtualization
- Data Center
- HPE
---
