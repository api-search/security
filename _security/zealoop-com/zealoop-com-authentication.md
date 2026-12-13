---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zealoop-com-openapi-generated.yml
  format: yaml
  label: Zealoop API
  slug: zealoop-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zealoop-com/openapi/_ae-authored/zealoop-com-openapi-generated.yml
auth_types: []
description: 'Zealoop uses two authentication mechanisms: HMAC‑signed identity payloads for the browser widget and a two‑step session‑cookie then workspace‑scoped bearer token for the REST API.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Zealoop Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zealoop declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Zealoop
provider_slug: zealoop-com
scheme_count: 2
schemes:
- evidence: You compute an HMAC‑SHA256 of the customer’s email using that secret, on your server, and pass the result to the widget alongside the address.
  how_to_obtain: Compute HMAC‑SHA256 of the email with the workspace widget secret on your server and include the hex digest as the `signature` field in the `Zealoop("identify", …)` call.
  location: body
  name: Widget HMAC identity
  type: hmac
- evidence: You exchange it for a workspace‑scoped bearer token, and the exchange is where membership is checked.
  header: Authorization
  how_to_obtain: POST to /api/auth/login with email and password to set a session cookie, then POST to /api/auth/token with `orgId` to receive a bearer token.
  location: header
  name: Workspace bearer token
  token_url: https://api.zealoop.com/api/auth/token
  type: http-bearer
slug: zealoop-com-authentication
source_filename: zealoop-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.zealoop.com/docs/identity
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.zealoop.com/docs/identity\nsources:\n- https://www.zealoop.com/docs/identity\n- https://www.zealoop.com/docs/api\n- https://www.zealoop.com/docs/quickstart\n- https://www.zealoop.com/compare/customer-onboarding-automation-zealoop\ndescription: 'Zealoop uses two authentication mechanisms: HMAC‑signed identity payloads for the browser widget and a two‑step session‑cookie then\n  workspace‑scoped bearer token for the REST API.'\nschemes:\n- type: hmac\n  name: Widget HMAC identity\n  evidence: You compute an HMAC‑SHA256 of the customer’s email using that secret, on your server, and pass the result to the widget alongside\n    the address.\n  location: body\n  how_to_obtain: Compute HMAC‑SHA256 of the email with the workspace widget secret on your server and include the hex digest as the `signature`\n    field in the `Zealoop(\"identify\", …)` call.\n- type: http-bearer\n\
  \  name: Workspace bearer token\n  evidence: You exchange it for a workspace‑scoped bearer token, and the exchange is where membership is checked.\n  location: header\n  header: Authorization\n  token_url: https://api.zealoop.com/api/auth/token\n  how_to_obtain: POST to /api/auth/login with email and password to set a session cookie, then POST to /api/auth/token with `orgId` to receive\n    a bearer token.\nnote: No OAuth flows, API keys, or other schemes are documented.\ndocs: https://www.zealoop.com/docs/identity\n"
source_yaml_url: https://artifacts.apis.io/zealoop-com/authentication/zealoop-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Customer Service
- Software-as-a-Service
- Chatbots
- Automation
---
