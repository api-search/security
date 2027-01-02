---
anonymous_access: false
api_key_in: []
api_specs:
- filename: welkin-health-openapi-generated.yml
  format: yaml
  label: Welkin Health API
  slug: welkin-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/welkin-health/openapi/_ae-authored/welkin-health-openapi-generated.yml
auth_types: []
description: Authentication for Welkin Health API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Welkin Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: Welkin Health declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Welkin Health
provider_slug: welkin-health
scheme_count: 2
schemes:
- credential: API Client (auto-generated key/secret pair created in Welkin Admin -> API Clients), scoped by Security Policies, Roles and Instance Access
  evidence: Request to receive a token, which is necessary to work with other requests.
  flows:
  - client_credentials
  how_to_obtain: POST to the token endpoint with a JSON body containing the client secret.
  name: Client Credentials Token
  request_body: '{"secret": "<client secret>"}'
  token_endpoint_operation: Get_Token
  token_lifetime: 60 minutes
  token_lifetime_text: The token is valid for 60 minutes.
  token_url: https://api.live.welkincloud.io/{tenantName}/admin/api_clients/{clientName}
  type: oauth2
- evidence: Bearer token issued successfully
  header: Authorization
  how_to_obtain: Use the token returned from the client credentials token request.
  location: header
  name: Bearer Token
  type: http-bearer
slug: welkin-health-authentication
source_filename: welkin-health-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.welkinhealth.com/admin/security/configuring-two-factor-authentication.md
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.welkinhealth.com/admin/security/configuring-two-factor-authentication.md\nsources:\n- https://docs.welkinhealth.com/admin/security/configuring-two-factor-authentication.md\n- https://docs.welkinhealth.com/api-reference/authentication.md\n- https://docs.welkinhealth.com/integrations/drfirst-erx/erx-tokens.md\n- https://docs.welkinhealth.com/getting-started/llms.txt\n- https://docs.welkinhealth.com/api-reference/overview.md\n- https://docs.welkinhealth.com/admin/apis-and-integrations/provisioning-api-client.md\ndescription: Authentication for Welkin Health API\nschemes:\n- type: oauth2\n  name: Client Credentials Token\n  evidence: Request to receive a token, which is necessary to work with other requests.\n  flows:\n  - client_credentials\n  token_url: https://api.live.welkincloud.io/{tenantName}/admin/api_clients/{clientName}\n  how_to_obtain: POST to the token endpoint\
  \ with a JSON body containing the client\n    secret.\n  token_lifetime: 60 minutes\n  token_lifetime_text: The token is valid for 60 minutes.\n  request_body: '{\"secret\": \"<client secret>\"}'\n  token_endpoint_operation: Get_Token\n  credential: API Client (auto-generated key/secret pair created in Welkin Admin ->\n    API Clients), scoped by Security Policies, Roles and Instance Access\n- type: http-bearer\n  name: Bearer Token\n  evidence: Bearer token issued successfully\n  location: header\n  header: Authorization\n  how_to_obtain: Use the token returned from the client credentials token request.\ndocs: https://docs.welkinhealth.com/api-reference/authentication.md\nnote: The token request is a Welkin-specific JSON POST (secret in body), not a standard\n  RFC 6749 client_credentials form request; modelled as oauth2/client_credentials\n  by the extractor.\n"
source_yaml_url: https://artifacts.apis.io/welkin-health/authentication/welkin-health-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Healthcare
- Care Management
- Telehealth
- Remote Patient Monitoring
- Patient Engagement
- Digital Health
---
