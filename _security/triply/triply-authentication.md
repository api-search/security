---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Triply Authentication
name_suffix: Authentication
oauth_flows: []
overview: Triply declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Triply
provider_slug: triply
scheme_count: 3
schemes:
- applies_to: https://developers.triply.co/
  description: You sign in with a one-time code sent to your work email. It expires after 10 minutes, and repeated wrong codes block further attempts for a while. A session lasts up to 12 hours and only in the browser tab you signed in from.
  name: developer-portal-email-otp
  provisioning: A developer account. Triply adds you.
  type: email-one-time-code
- applies_to: webhook deliveries (Triply to partner endpoint)
  description: Compute HMAC-SHA256 of timestamp + "." + raw body with your signing secret, as hex, and compare it with a v1= value. Reject timestamps older than five minutes.
  docs: https://developers.triply.co/guide/signing-secrets
  headers:
  - X-Triply-Timestamp
  - X-Triply-Signature
  name: webhook-hmac-signature
  rotation: For 24 hours after rotation each delivery carries two signatures, v1=<new>,v1=<old>.
  secrets: Each agency has a test secret and a live secret. The secret is 64 hexadecimal characters.
  type: hmac-sha256-signature
- description: Not documented publicly. "How do I get API access? Book a demo and tell us what you run today." (https://triply.co/developers/api)
  name: rest-api-access
  type: unknown
slug: triply-authentication
source_filename: triply-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developers.triply.co/guide/security\ndocs: https://developers.triply.co/guide/security\nsummary: Triply documents no public API credential scheme; API access is arranged through sales (Orbit/Signature plans). The public developer surface authenticates in two ways - developer-portal sign-in by emailed one-time code, and HMAC-SHA256 signing of outbound webhook deliveries with a per-mode signing secret.\nschemes:\n- name: developer-portal-email-otp\n  type: email-one-time-code\n  applies_to: https://developers.triply.co/\n  description: You sign in with a one-time code sent to your work email. It expires after 10 minutes, and repeated wrong codes block further attempts for a while. A session lasts up to 12 hours and only in the browser tab you signed in from.\n  provisioning: A developer account. Triply adds you.\n- name: webhook-hmac-signature\n  type: hmac-sha256-signature\n  applies_to: webhook deliveries (Triply to\
  \ partner endpoint)\n  headers: [X-Triply-Timestamp, X-Triply-Signature]\n  description: Compute HMAC-SHA256 of timestamp + \".\" + raw body with your signing secret, as hex, and compare it with a v1= value. Reject timestamps older than five minutes.\n  secrets: Each agency has a test secret and a live secret. The secret is 64 hexadecimal characters.\n  rotation: For 24 hours after rotation each delivery carries two signatures, v1=<new>,v1=<old>.\n  docs: https://developers.triply.co/guide/signing-secrets\n- name: rest-api-access\n  type: unknown\n  description: Not documented publicly. \"How do I get API access? Book a demo and tell us what you run today.\" (https://triply.co/developers/api)\n"
source_yaml_url: https://artifacts.apis.io/triply/authentication/triply-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Travel
- Payments
- Fintech
- Webhook
- Africa
- MultiCurrency Wallets
- Checkout
- Travel Agencies
---
