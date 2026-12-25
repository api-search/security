---
anonymous_access: true
api_key_in: []
api_specs:
- filename: eventsiq-io-openapi-generated.yml
  format: yaml
  label: EventsIQ Lead Intake and Postback API
  slug: inbound-webhook
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventsiq-io/openapi/_ae-authored/eventsiq-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: EventsIQ Authentication
name_suffix: Authentication
oauth_flows: []
overview: EventsIQ declares 6 security scheme(s) across its OpenAPI definitions.
provider_name: EventsIQ
provider_slug: eventsiq-io
scheme_count: 6
schemes:
- applies_to:
  - post_api_hooks_in_endpointkey
  description: Endpoint URL `https://app.eventsiq.io/api/hooks/in/<key>`. The key in it is the password.
  in: path
  name: endpoint-key-in-path
  quote: The key in it is the password
  type: apiKey
- algorithm: HMAC-SHA256 of the raw body, hex, optional sha256= prefix
  applies_to:
  - post_api_hooks_in_endpointkey
  description: Turned on per source with "Require a signature"; secret is the Signing secret under Developer details. Legacy header X-Formwork-Signature accepted until 13 January 2027. Making a new secret revokes the old one at once.
  failure: 401 Invalid signature.
  header: X-EventsIQ-Signature
  in: header
  name: inbound-webhook-signature
  optional: true
  type: hmac-signature
- applies_to:
  - post_api_webhooks_google
  description: A Webhook key unique to the source that Google sends back with every lead form delivery; mismatch answers 403.
  docs: https://www.eventsiq.io/docs/google-lead-forms
  field: google_key
  in: body
  name: google-webhook-key
  type: apiKey
- applies_to:
  - get_cv
  description: The /cv postback carries no credential; it is matched to an account by the click_id or lead_id in the query string.
  docs: https://www.eventsiq.io/docs/postbacks
  name: postback-click-or-lead-id
  type: none
- applies_to:
  - mcp
  description: Keys made in Settings > AI assistants, Read only or Read and write, shown once, up to 10 live keys per person, revocable (revocation cannot be undone). Demo accounts cannot make keys.
  docs: https://www.eventsiq.io/docs/ai-assistants
  header: 'Authorization: Bearer <your key>'
  key_prefix: eiq_live_
  name: mcp-bearer-key
  scheme: bearer
  type: http
- applies_to:
  - mcp
  description: Apps that support MCP sign in need only the address https://app.eventsiq.io/mcp; the app opens EventsIQ, you sign in, choose what it may do (Read only or Read and write), and allow it. The docs say "sign in" and do not name OAuth or publish its endpoints.
  docs: https://www.eventsiq.io/docs/ai-assistants
  name: mcp-sign-in
  type: oauth2
slug: eventsiq-io-authentication
source_filename: eventsiq-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: EventsIQ authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://www.eventsiq.io/docs/inbound-webhook.md\ndocs: https://www.eventsiq.io/docs/inbound-webhook\ndoc_pages:\n- https://www.eventsiq.io/docs/inbound-webhook\n- https://www.eventsiq.io/docs/google-lead-forms\n- https://www.eventsiq.io/docs/postbacks\n- https://www.eventsiq.io/docs/ai-assistants\nnote: The generated OpenAPI declares no securitySchemes (derive-authentication.py found none), so this profile is read from the docs.\nschemes:\n- name: endpoint-key-in-path\n  type: apiKey\n  in: path\n  applies_to: [post_api_hooks_in_endpointkey]\n  description: \"Endpoint URL `https://app.eventsiq.io/api/hooks/in/<key>`. The key in it is the password.\"\n  quote: The key in it is the password\n- name: inbound-webhook-signature\n  type: hmac-signature\n  in: header\n  header: X-EventsIQ-Signature\n  algorithm: HMAC-SHA256 of the raw body, hex, optional sha256= prefix\n  optional: true\n  applies_to:\
  \ [post_api_hooks_in_endpointkey]\n  description: Turned on per source with \"Require a signature\"; secret is the Signing secret under Developer details. Legacy header X-Formwork-Signature accepted until 13 January 2027. Making a new secret revokes the old one at once.\n  failure: 401 Invalid signature.\n- name: google-webhook-key\n  type: apiKey\n  in: body\n  field: google_key\n  applies_to: [post_api_webhooks_google]\n  description: A Webhook key unique to the source that Google sends back with every lead form delivery; mismatch answers 403.\n  docs: https://www.eventsiq.io/docs/google-lead-forms\n- name: postback-click-or-lead-id\n  type: none\n  applies_to: [get_cv]\n  description: The /cv postback carries no credential; it is matched to an account by the click_id or lead_id in the query string.\n  docs: https://www.eventsiq.io/docs/postbacks\n- name: mcp-bearer-key\n  type: http\n  scheme: bearer\n  applies_to: [mcp]\n  key_prefix: eiq_live_\n  header: \"Authorization: Bearer <your\
  \ key>\"\n  description: Keys made in Settings > AI assistants, Read only or Read and write, shown once, up to 10 live keys per person, revocable (revocation cannot be undone). Demo accounts cannot make keys.\n  docs: https://www.eventsiq.io/docs/ai-assistants\n- name: mcp-sign-in\n  type: oauth2\n  applies_to: [mcp]\n  description: Apps that support MCP sign in need only the address https://app.eventsiq.io/mcp; the app opens EventsIQ, you sign in, choose what it may do (Read only or Read and write), and allow it. The docs say \"sign in\" and do not name OAuth or publish its endpoints.\n  docs: https://www.eventsiq.io/docs/ai-assistants\n"
source_yaml_url: https://artifacts.apis.io/eventsiq-io/authentication/eventsiq-io-authentication.yml
summary_line: 6 schemes
tags:
- Company
- Lead Distribution
- Lead Generation
- Ad Tracking
- Conversion API
- Marketing
- Webhooks
- MCP
---
