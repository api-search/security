---
anonymous_access: false
api_key_in: []
auth_types: []
description: Trainual supports authentication via Okta using OpenID Connect (OIDC).
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Trainual Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trainual declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Trainual
provider_slug: trainual
scheme_count: 1
schemes:
- evidence: Select “ OIDC - OpenID Connect ” as the sign-on method.
  flows:
  - authorization_code
  how_to_obtain: Create an Okta application with OIDC sign‑on method, then copy the client ID, client secret, and issuer URI from Okta into Trainular’s integration settings.
  name: Okta OIDC
  type: oauth2
slug: trainual-authentication
source_filename: trainual-authentication.yml
source_heading: Authentication Profile
source_url: https://help.trainual.com/en/multi-factor-authentication-mfa-login
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.trainual.com/en/multi-factor-authentication-mfa-login\nsources:\n- https://help.trainual.com/en/multi-factor-authentication-mfa-login\n- https://help.trainual.com/en/okta-sso-setup-guide\ndescription: Trainual supports authentication via Okta using OpenID Connect (OIDC).\nschemes:\n- type: oauth2\n  name: Okta OIDC\n  evidence: Select “ OIDC - OpenID Connect ” as the sign-on method.\n  flows:\n  - authorization_code\n  how_to_obtain: Create an Okta application with OIDC sign‑on method, then copy the client ID, client secret, and issuer URI from Okta into Trainular’s\n    integration settings.\ndocs: https://help.trainual.com/en/multi-factor-authentication-mfa-login\n"
source_yaml_url: https://artifacts.apis.io/trainual/authentication/trainual-authentication.yml
summary_line: 1 scheme
tags:
- Training
- Performance
- Artificial Intelligence
- Documentation
---
