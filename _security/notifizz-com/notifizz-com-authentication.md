---
anonymous_access: false
api_key_in: []
api_specs:
- filename: notifizz-com-openapi-generated.yml
  format: yaml
  label: Notifizz API
  slug: notifizz-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifizz-com/openapi/_ae-authored/notifizz-com-openapi-generated.yml
auth_types: []
description: Authentication schemes for Notifizz Notification Widget
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Notifizz Authentication
name_suffix: Authentication
oauth_flows: []
overview: Notifizz declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Notifizz
provider_slug: notifizz-com
scheme_count: 3
schemes:
- evidence: 'Pass `authType: ''firebase''` and a Firebase ID token to the widget.'
  how_to_obtain: Obtain a Firebase ID token via `auth.currentUser.getIdToken()` from the Firebase client SDK.
  location: body
  name: firebase
  type: http-bearer
- evidence: '`authType: "none"` does not verify the user. Anyone with the API key and a `userId` can read that user''s inbox.'
  how_to_obtain: No credentials required beyond the `apiKey`; use for local development only.
  location: body
  name: none
  type: other
- evidence: When `PubliclySignedJwt` is the configured strategy, the widget reads the JWT from your existing identity provider session and passes it to Notifizz transparently.
  how_to_obtain: Configure a JWKS URL and expected claims in the Notifizz dashboard; the widget obtains the JWT from the provider session automatically.
  name: PubliclySignedJwt
  type: other
slug: notifizz-com-authentication
source_filename: notifizz-com-authentication.yml
source_heading: Authentication Profile
source_url: https://notifizz.com/docs/concepts/authentication.md
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://notifizz.com/docs/concepts/authentication.md\nsources:\n- https://notifizz.com/docs/concepts/authentication.md\n- https://notifizz.com/docs/sdks/authentication/overview.md\n- https://notifizz.com/docs/sdks/authentication/firebase.md\n- https://notifizz.com/docs/sdks/authentication/backend-tokens.md\ndescription: Authentication schemes for Notifizz Notification Widget\nschemes:\n- type: http-bearer\n  name: firebase\n  evidence: 'Pass `authType: ''firebase''` and a Firebase ID token to the widget.'\n  location: body\n  how_to_obtain: Obtain a Firebase ID token via `auth.currentUser.getIdToken()` from the Firebase client SDK.\n- type: other\n  name: none\n  evidence: '`authType: \"none\"` does not verify the user. Anyone with the API key and a `userId` can read that user''s inbox.'\n  location: body\n  how_to_obtain: No credentials required beyond the `apiKey`; use for local\
  \ development only.\n- type: other\n  name: PubliclySignedJwt\n  evidence: When `PubliclySignedJwt` is the configured strategy, the widget reads the JWT from your existing identity provider session and passes\n    it to Notifizz transparently.\n  how_to_obtain: Configure a JWKS URL and expected claims in the Notifizz dashboard; the widget obtains the JWT from the provider session automatically.\nnote: All schemes are passed as options to the widget initialization; no HTTP Authorization header is used. 1 extracted row(s) were dropped because\n  their quote was not on the page.\ndocs: https://notifizz.com/docs/concepts/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/notifizz-com/authentication/notifizz-com-authentication.yml
summary_line: 3 schemes
tags:
- Notification
- Artificial Intelligence
- Email
- In-App Messaging
- Developer Tools
- Analytics
---
