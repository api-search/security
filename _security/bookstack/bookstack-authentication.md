---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for BookStack as documented
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: BookStack Authentication
name_suffix: Authentication
oauth_flows: []
overview: BookStack declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: BookStack
provider_slug: bookstack
scheme_count: 3
schemes:
- authorize_url: https://instance.authsystem.example.com/v1/authorize
  evidence: OpenID Connect (OIDC) can be used within BookStack as a primary method of authentication.
  flows:
  - authorization_code
  how_to_obtain: Set OIDC_CLIENT_ID and OIDC_CLIENT_SECRET in the .env file.
  name: OpenID Connect
  type: oauth2
- evidence: BookStack can be configured to utilise a SAML 2.0 based authentication provider as a solution for users to log-in, log-out and self-register within BookStack.
  how_to_obtain: Set AUTH_METHOD = saml2 and related SAML variables in the .env file.
  name: SAML 2.0
  type: other
- evidence: BookStack can be configured to allow LDAP based user login.
  how_to_obtain: Set AUTH_METHOD = ldap and LDAP connection variables in the .env file.
  name: LDAP
  type: other
slug: bookstack-authentication
source_filename: bookstack-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.codeberg.org/security/2fa/
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.codeberg.org/security/2fa/\nsources:\n- https://docs.codeberg.org/security/2fa/\n- https://www.bookstackapp.com/docs/admin/oidc-auth/\n- https://www.bookstackapp.com/docs/admin/saml2-auth/\n- https://www.bookstackapp.com/docs/admin/ldap-auth/\ndescription: Authentication methods for BookStack as documented\nschemes:\n- type: oauth2\n  name: OpenID Connect\n  evidence: OpenID Connect (OIDC) can be used within BookStack as a primary method of authentication.\n  flows:\n  - authorization_code\n  authorize_url: https://instance.authsystem.example.com/v1/authorize\n  how_to_obtain: Set OIDC_CLIENT_ID and OIDC_CLIENT_SECRET in the .env file.\n- type: other\n  name: SAML 2.0\n  evidence: BookStack can be configured to utilise a SAML 2.0 based authentication provider as a solution for users to log-in, log-out and self-register\n    within BookStack.\n  how_to_obtain: Set AUTH_METHOD\
  \ = saml2 and related SAML variables in the .env file.\n- type: other\n  name: LDAP\n  evidence: BookStack can be configured to allow LDAP based user login.\n  how_to_obtain: Set AUTH_METHOD = ldap and LDAP connection variables in the .env file.\ndocs: https://docs.codeberg.org/security/2fa/\n"
source_yaml_url: https://artifacts.apis.io/bookstack/authentication/bookstack-authentication.yml
summary_line: 3 schemes
tags:
- Wiki
- Documentation
- Knowledge Base
- Self-Hosted
- Open Source
- Content Management
---
