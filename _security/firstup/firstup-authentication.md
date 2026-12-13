---
anonymous_access: false
api_key_in: []
auth_types: []
description: 'Firstup APIs use OAuth 2.0. All authentication flows result in an access token, which must be included in your API requests: Authorization: Bearer <access_token>'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Firstup Authentication
name_suffix: Authentication
oauth_flows: []
overview: Firstup declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Firstup
provider_slug: firstup
scheme_count: 1
schemes:
- authorize_url: https://auth.socialchorus.com/oauth/authorize
  evidence: 'All authentication flows result in an access token, which must be included in your API requests:


    ```http

    Authorization: Bearer <access_token>

    ```'
  flows:
  - authorization_code
  - client_credentials
  - jwt_bearer
  how_to_obtain: Contact your Firstup representative to request an OAuth application and obtain a client ID, client secret, and other required parameters (e.g., redirect URI, public key).
  name: Firstup OAuth2
  type: oauth2
slug: firstup-authentication
source_filename: firstup-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.firstup.io/gettingstarted/supported-authentication-methods.md
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.firstup.io/gettingstarted/supported-authentication-methods.md\nsources:\n- https://developers.firstup.io/gettingstarted/supported-authentication-methods.md\n- https://developers.firstup.io/authorization/authenticationandauthorization.md\n- https://developers.firstup.io/authorization/authentication-methods.md\n- https://developers.firstup.io/authorization/auth-code-grant-pkce.md\ndescription: 'Firstup APIs use OAuth 2.0. All authentication flows result in an access token, which must be included in your API requests: Authorization:\n  Bearer <access_token>'\nschemes:\n- type: oauth2\n  name: Firstup OAuth2\n  evidence: 'All authentication flows result in an access token, which must be included in your API requests:\n\n\n    ```http\n\n    Authorization: Bearer <access_token>\n\n    ```'\n  flows:\n  - authorization_code\n  - client_credentials\n  - jwt_bearer\n\
  \  authorize_url: https://auth.socialchorus.com/oauth/authorize\n  how_to_obtain: Contact your Firstup representative to request an OAuth application and obtain a client ID, client secret, and other required\n    parameters (e.g., redirect URI, public key).\ndocs: https://developers.firstup.io/gettingstarted/supported-authentication-methods.md\n"
source_yaml_url: https://artifacts.apis.io/firstup/authentication/firstup-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Employee Communications
- Human Resources
- Internal Communications
- Engagement
- Software-as-a-Service
---
