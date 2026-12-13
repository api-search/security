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
description: Authentication schemes for Notifizz as published on the documentation pages.
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Notifizz Authentication
name_suffix: Authentication
oauth_flows: []
overview: Notifizz declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Notifizz
provider_slug: notifizz-com
scheme_count: 5
schemes:
- evidence: sdkSecretKey — backend → POST /v1/events/track (Bearer + body field).
  header: Authorization
  how_to_obtain: Found in Environment settings → API Keys → “SDK Secret”.
  location: header
  name: sdkSecretKey
  type: http-bearer
- evidence: Front API Key — frontend → widget apiKey option, used by /v1/users/auth .
  how_to_obtain: Found in Environment settings → API Keys → “Front API Key”.
  location: body
  name: Front API Key
  type: apiKey
- evidence: Backend token authentication ties the widget session to your existing auth system. Your backend HMAC-signs a token per user with the Notifizz Node SDK, and the frontend passes it (with userId and userEmail ) to the widget.
  how_to_obtain: Generate with client.generateHashedToken(userId) using the authSecretKey.
  location: body
  name: Backend Token
  type: other
- evidence: The widget passes a Firebase ID token; Notifizz verifies it server-side against Firebase.
  how_to_obtain: Obtain ID token from Firebase client SDK after signIn.
  location: body
  name: Firebase
  type: other
- evidence: 'authType: "none" does not verify the user. Anyone with the API key and a userId can read that user’s inbox.'
  how_to_obtain: No credentials required beyond the Front API Key.
  location: body
  name: None
  type: other
slug: notifizz-com-authentication
source_filename: notifizz-com-authentication.yml
source_heading: Authentication Profile
source_url: https://notifizz.com/docs/environments/api-keys
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://notifizz.com/docs/environments/api-keys\nsources:\n- https://notifizz.com/docs/environments/api-keys\n- https://notifizz.com/docs/concepts/authentication\n- https://notifizz.com/docs/sdks/authentication/backend-tokens\n- https://notifizz.com/docs/sdks/authentication/overview\ndescription: Authentication schemes for Notifizz as published on the documentation pages.\nschemes:\n- type: http-bearer\n  name: sdkSecretKey\n  evidence: sdkSecretKey — backend → POST /v1/events/track (Bearer + body field).\n  location: header\n  header: Authorization\n  how_to_obtain: Found in Environment settings → API Keys → “SDK Secret”.\n- type: apiKey\n  name: Front API Key\n  evidence: Front API Key — frontend → widget apiKey option, used by /v1/users/auth .\n  location: body\n  how_to_obtain: Found in Environment settings → API Keys → “Front API Key”.\n- type: other\n  name: Backend Token\n\
  \  evidence: Backend token authentication ties the widget session to your existing auth system. Your backend HMAC-signs a token per user with the\n    Notifizz Node SDK, and the frontend passes it (with userId and userEmail ) to the widget.\n  location: body\n  how_to_obtain: Generate with client.generateHashedToken(userId) using the authSecretKey.\n- type: other\n  name: Firebase\n  evidence: The widget passes a Firebase ID token; Notifizz verifies it server-side against Firebase.\n  location: body\n  how_to_obtain: Obtain ID token from Firebase client SDK after signIn.\n- type: other\n  name: None\n  evidence: 'authType: \"none\" does not verify the user. Anyone with the API key and a userId can read that user’s inbox.'\n  location: body\n  how_to_obtain: No credentials required beyond the Front API Key.\nnote: OAuth2 flows are not described in the provided pages.\ndocs: https://notifizz.com/docs/environments/api-keys\n"
source_yaml_url: https://artifacts.apis.io/notifizz-com/authentication/notifizz-com-authentication.yml
summary_line: 5 schemes
tags:
- Notification
- Artificial Intelligence
- Email
- In-App Messaging
- Developer Tools
- Analytics
---
