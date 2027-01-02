---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wildfiresystems-openapi-generated.yml
  format: yaml
  label: Wildfire Systems API
  slug: wildfiresystems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wildfiresystems/openapi/_ae-authored/wildfiresystems-openapi-generated.yml
auth_types: []
description: Wildfire REST APIs (api.wfi.re) authenticate every request with a custom HMAC-SHA256 Authorization header (scheme WFAV1) built from the application ID, application secret, a timestamp and a per-device token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Wildfire Systems Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wildfire Systems declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Wildfire Systems
provider_slug: wildfiresystems
scheme_count: 1
schemes:
- companion_headers:
  - X-WF-DateTime
  evidence: 'The app ID and app secret are used with the request URL and timestamp to authenticate a request. (collection pre-request script: var authorization = "WFAV1 " + [appID, appSignature, deviceToken, senderToken].join(":");)'
  format: WFAV1 {app_id}:{signature}:{device_token}:{sender_token}
  header: Authorization
  how_to_obtain: Request credentials at clientsuccess@wildfire-corp.com.
  in: header
  name: WFAV1 HMAC signature
  notes:
  - Every API request requires a device token (other than the initial request to create a device and receive a token).
  - A device token may expire for any reason at any time and, if expired, will result in a 403 error code.
  - senderToken is only used inside Wildfire for internal operations. Wildfire partners should set this to an empty string.
  - Each application has its own secret and may have an exclusive allowed scope (e.g. an Admin Application for global requests such as commission records, a Client Application restricted to single-device requests).
  signing: HMAC-SHA256 (hex) over "{X-WF-DateTime}\n{device_token}\n{sender_token}\n" keyed with the application secret
  type: apiKey
slug: wildfiresystems-authentication
source_filename: wildfiresystems-authentication.yml
source_heading: Authentication Profile
source_url: https://documenter.getpostman.com/view/24961/RWgqVyV2
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://documenter.getpostman.com/view/24961/RWgqVyV2\nsources:\n- https://documenter.getpostman.com/view/24961/RWgqVyV2\n- openapi/_original/wildfiresystems-postman-collection.json\n- https://kb.wildfire-corp.com/partner-oauth-integration-guide.md\ndescription: Wildfire REST APIs (api.wfi.re) authenticate every request with a custom HMAC-SHA256 Authorization header (scheme WFAV1) built from the application ID, application secret, a timestamp and a per-device token.\nschemes:\n- type: apiKey\n  name: WFAV1 HMAC signature\n  in: header\n  header: Authorization\n  format: 'WFAV1 {app_id}:{signature}:{device_token}:{sender_token}'\n  companion_headers:\n  - X-WF-DateTime\n  signing: HMAC-SHA256 (hex) over \"{X-WF-DateTime}\\n{device_token}\\n{sender_token}\\n\" keyed with the application secret\n  evidence: 'The app ID and app secret are used with the request URL and timestamp to authenticate a request. (collection pre-request\
  \ script: var authorization = \"WFAV1 \" + [appID, appSignature, deviceToken, senderToken].join(\":\");)'\n  how_to_obtain: 'Request credentials at clientsuccess@wildfire-corp.com.'\n  notes:\n  - 'Every API request requires a device token (other than the initial request to create a device and receive a token).'\n  - 'A device token may expire for any reason at any time and, if expired, will result in a 403 error code.'\n  - 'senderToken is only used inside Wildfire for internal operations. Wildfire partners should set this to an empty string.'\n  - Each application has its own secret and may have an exclusive allowed scope (e.g. an Admin Application for global requests such as commission records, a Client Application restricted to single-device requests).\nnot_api_auth:\n  - The OAuth flows in the knowledge base (Partner OAuth Integration Guide, extension/shopping-portal authentication) describe Wildfire integrating with the PARTNER's OAuth server to identify end users; they are not how\
  \ callers authenticate to the Wildfire API.\ndocs: https://documenter.getpostman.com/view/24961/RWgqVyV2\n"
source_yaml_url: https://artifacts.apis.io/wildfiresystems/authentication/wildfiresystems-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Fintech
- Loyalty
- Rewards
- Cashback
- Affiliate Marketing
- Commerce
- Coupons
---
