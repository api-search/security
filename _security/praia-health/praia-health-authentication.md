---
anonymous_access: false
api_key_in: []
api_specs:
- filename: praia-health-openapi-generated.yml
  format: yaml
  label: Praia Health API
  slug: praia-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praia-health/openapi/_ae-authored/praia-health-openapi-generated.yml
auth_types: []
description: Authentication for Praia Health APIs uses OAuth2 Authorization Code flow with PKCE and Bearer tokens sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Praia Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: Praia Health declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Praia Health
provider_slug: praia-health
scheme_count: 1
schemes:
- authorize_url: https://<tenant-domain>/<tenant-id>/b2c_1a_<policy-id>_signuporsignin/oauth2/v2.0/authorize
  evidence: Your clients should send a request with an Authorization request header which the server must validate.
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: Register an application with SPI to receive a client_id (and client_secret if not using PKCE). Use the Authorization Code with PKCE flow to obtain an access_token (Bearer) from the token endpoint.
  location: header
  name: Bearer
  type: http-bearer
slug: praia-health-authentication
source_filename: praia-health-authentication.yml
source_heading: Authentication Profile
source_url: https://api.praiahealth.com/docs/spi/01_guides/03_quick-start-api-auth/
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.praiahealth.com/docs/spi/01_guides/03_quick-start-api-auth/\nsources:\n- https://api.praiahealth.com/docs/spi/01_guides/03_quick-start-api-auth/\n- https://api.praiahealth.com/docs/spi/01_guides/15_authorize_by_id_token/\n- https://api.praiahealth.com/docs/spi/03_references/02_api-post-token/\n- https://api.praiahealth.com/docs/spi/01_guides/01_quick-start-login/\ndescription: Authentication for Praia Health APIs uses OAuth2 Authorization Code flow with PKCE and Bearer tokens sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Your clients should send a request with an Authorization request header which the server must validate.\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  authorize_url: https://<tenant-domain>/<tenant-id>/b2c_1a_<policy-id>_signuporsignin/oauth2/v2.0/authorize\n  how_to_obtain:\
  \ Register an application with SPI to receive a client_id (and client_secret if not using PKCE). Use the Authorization Code with\n    PKCE flow to obtain an access_token (Bearer) from the token endpoint.\nnote: Token endpoint URL is https://<tenant-domain>/<tenant-id>/b2c_1a_<policy-id>_signuporsignin/oauth2/v2.0/token as documented in the POST\n  /token reference.\ndocs: https://api.praiahealth.com/docs/spi/01_guides/03_quick-start-api-auth/\n"
source_yaml_url: https://artifacts.apis.io/praia-health/authentication/praia-health-authentication.yml
summary_line: 1 scheme
tags:
- Patient Experience
- Digital Health
- Health System Platform
- Artificial Intelligence
- Patient Engagement
- Portal Integration
---
