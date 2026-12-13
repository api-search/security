---
anonymous_access: false
api_key_in: []
api_specs:
- filename: revenuedot-app-openapi-generated.yml
  format: yaml
  label: RevenueDot API
  slug: revenuedot-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuedot-app/openapi/_ae-authored/revenuedot-app-openapi-generated.yml
auth_types: []
description: Authentication schemes for RevenueDot APIs
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: RevenueDot Authentication
name_suffix: Authentication
oauth_flows: []
overview: RevenueDot declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: RevenueDot
provider_slug: revenuedot-app
scheme_count: 5
schemes:
- evidence: 'Send every key as a bearer token: `Authorization: Bearer <key>`.'
  header: Authorization
  how_to_obtain: Created with the app; read with `GET /v2/projects/{project_id}/apps/{app_id}/public_api_keys` or on the app's dashboard page.
  location: header
  name: publicApiKey
  type: http-bearer
- evidence: 'Send every key as a bearer token: `Authorization: Bearer <key>`.'
  header: Authorization
  how_to_obtain: Created via `POST /v2/projects/{project_id}/api_keys` or the dashboard's API keys page.
  location: header
  name: secretApiKey
  type: http-bearer
- evidence: 'A subscriber access token: `rdat_...` from `POST /v2/projects/{project_id}/apps/{app_id}/authenticate`.'
  header: Authorization
  how_to_obtain: Obtain by calling `POST /v2/projects/{project_id}/apps/{app_id}/authenticate`.
  location: header
  name: subscriberToken
  type: http-bearer
- evidence: Google-signed OIDC token of a Pub/Sub push subscription. Checked only when the app's `pubsub_audience` credential is set.
  header: Authorization
  how_to_obtain: Provided by Google Pub/Sub when configured.
  location: header
  name: googlePubSubOidc
  type: http-bearer
- evidence: The dashboard session cookie from `POST /auth/login`. It authorizes `/v2` for every project the user belongs to.
  how_to_obtain: Obtained by logging into the dashboard via `POST /auth/login`.
  location: cookie
  name: dashboardSession
  type: other
slug: revenuedot-app-authentication
source_filename: revenuedot-app-authentication.yml
source_heading: Authentication Profile
source_url: https://revenuedot.app/docs/concepts/projects-and-apps.md
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://revenuedot.app/docs/concepts/projects-and-apps.md\nsources:\n- https://revenuedot.app/docs/concepts/projects-and-apps.md\n- https://revenuedot.app/docs/api/authentication.md\n- https://revenuedot.app/docs/api/authentication\n- https://revenuedot.app/docs/guides/trusted-entitlements.md\ndescription: Authentication schemes for RevenueDot APIs\nschemes:\n- type: http-bearer\n  name: publicApiKey\n  evidence: 'Send every key as a bearer token: `Authorization: Bearer <key>`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Created with the app; read with `GET /v2/projects/{project_id}/apps/{app_id}/public_api_keys` or on the app's dashboard page.\n- type: http-bearer\n  name: secretApiKey\n  evidence: 'Send every key as a bearer token: `Authorization: Bearer <key>`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Created via `POST /v2/projects/{project_id}/api_keys`\
  \ or the dashboard's API keys page.\n- type: http-bearer\n  name: subscriberToken\n  evidence: 'A subscriber access token: `rdat_...` from `POST /v2/projects/{project_id}/apps/{app_id}/authenticate`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain by calling `POST /v2/projects/{project_id}/apps/{app_id}/authenticate`.\n- type: http-bearer\n  name: googlePubSubOidc\n  evidence: Google-signed OIDC token of a Pub/Sub push subscription. Checked only when the app's `pubsub_audience` credential is set.\n  location: header\n  header: Authorization\n  how_to_obtain: Provided by Google Pub/Sub when configured.\n- type: other\n  name: dashboardSession\n  evidence: The dashboard session cookie from `POST /auth/login`. It authorizes `/v2` for every project the user belongs to.\n  location: cookie\n  how_to_obtain: Obtained by logging into the dashboard via `POST /auth/login`.\ndocs: https://revenuedot.app/docs/concepts/projects-and-apps.md\nnote: 2 extracted row(s) were dropped\
  \ because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/revenuedot-app/authentication/revenuedot-app-authentication.yml
summary_line: 5 schemes
tags:
- In-App Purchases
- Subscription
- SDK
- Paywalls
- Developer Tools
---
