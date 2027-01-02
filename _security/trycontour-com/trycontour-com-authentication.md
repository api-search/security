---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trycontour-com-calls-api-openapi.yml
  format: yaml
  label: Contour Calls API
  slug: trycontour-com-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trycontour-com/openapi/trycontour-com-calls-api-openapi.yml
- filename: trycontour-com-tasks-api-openapi.yml
  format: yaml
  label: Contour Tasks API
  slug: trycontour-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trycontour-com/openapi/trycontour-com-tasks-api-openapi.yml
- filename: trycontour-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Contour Webhook Endpoints API
  slug: trycontour-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trycontour-com/openapi/trycontour-com-webhook-endpoints-api-openapi.yml
auth_types: []
description: Authentication methods for Contour API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Contour Authentication
name_suffix: Authentication
oauth_flows: []
overview: Contour declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Contour
provider_slug: trycontour-com
scheme_count: 2
schemes:
- evidence: 'Every request carries your organization''s API key as a bearer token.


    Authorization: Bearer sk_cont_...'
  header: Authorization
  how_to_obtain: Create and revoke keys in the Contour dashboard under Settings → Developers. A key is shown once when created.
  location: header
  name: HTTPBearer
  type: http-bearer
- evidence: Requests we send to you do not carry your API key. They are authenticated by an HMAC signature in the `X-Contour-Signature` header instead.
  header: X-Contour-Signature
  how_to_obtain: Obtain the signing secret via the Rotate the signing secret endpoint; the secret is shown once in the response.
  location: header
  name: Webhook HMAC
  type: other
slug: trycontour-com-authentication
source_filename: trycontour-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.trycontour.com/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.trycontour.com/authentication.md\nsources:\n- https://docs.trycontour.com/authentication.md\n- https://docs.trycontour.com/api-reference/webhook-endpoints/rotate-secret.md\n- https://docs.trycontour.com/quickstart.md\ndescription: Authentication methods for Contour API\nschemes:\n- type: http-bearer\n  name: HTTPBearer\n  evidence: 'Every request carries your organization''s API key as a bearer token.\n\n\n    Authorization: Bearer sk_cont_...'\n  location: header\n  header: Authorization\n  how_to_obtain: Create and revoke keys in the Contour dashboard under Settings → Developers. A key is shown once when created.\n- type: other\n  name: Webhook HMAC\n  evidence: Requests we send to you do not carry your API key. They are authenticated by an HMAC signature in the `X-Contour-Signature` header\n    instead.\n  location: header\n  header: X-Contour-Signature\n  how_to_obtain:\
  \ Obtain the signing secret via the Rotate the signing secret endpoint; the secret is shown once in the response.\ndocs: https://docs.trycontour.com/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/trycontour-com/authentication/trycontour-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Voice AI
- Healthcare
- Telephony
- AI Agents
- Webhook
- Healthcare Operations
---
