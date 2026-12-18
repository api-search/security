---
anonymous_access: false
api_key_in: []
auth_types: []
description: The only documented inbound HTTP surface is the per-workspace automation webhook (paid plans). Requests are authenticated by an HMAC-SHA256 signature over the body using a workspace secret. No public API keys or OAuth for third-party developers are documented; the app itself uses interactive sign-in.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Engine Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Engine Labs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Engine Labs
provider_slug: engine-labs
scheme_count: 1
schemes:
- algorithm: HMAC-SHA256
  applies_to: co.new Automation Webhooks (POST to the per-workspace webhook URL)
  format: sha256=<hex HMAC-SHA256 of the raw JSON body>
  header: X-Webhook-Signature
  in: header
  name: webhook-hmac-signature
  note: Signature scheme modelled as an apiKey-in-header for the schema; it is a body signature, not a bearer key.
  rotation: Select Rotate secret to get a new secret. The current secret stops working.
  secret_issuance: Copy the secret from Automation -> Webhooks; "The secret is shown once, so store it somewhere safe."
  type: apiKey
slug: engine-labs-authentication
source_filename: engine-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.co.new/essentials/automation\ndocs: https://docs.co.new/essentials/automation\ndescription: The only documented inbound HTTP surface is the per-workspace automation webhook (paid plans). Requests are authenticated by an HMAC-SHA256 signature over the body using a workspace secret. No public API keys or OAuth for third-party developers are documented; the app itself uses interactive sign-in.\nschemes:\n- name: webhook-hmac-signature\n  type: apiKey\n  in: header\n  header: X-Webhook-Signature\n  format: sha256=<hex HMAC-SHA256 of the raw JSON body>\n  algorithm: HMAC-SHA256\n  applies_to: co.new Automation Webhooks (POST to the per-workspace webhook URL)\n  secret_issuance: Copy the secret from Automation -> Webhooks; \"The secret is shown once, so store it somewhere safe.\"\n  rotation: Select Rotate secret to get a new secret. The current secret stops working.\n  note: Signature scheme modelled as an apiKey-in-header\
  \ for the schema; it is a body signature, not a bearer key.\n"
source_yaml_url: https://artifacts.apis.io/engine-labs/authentication/engine-labs-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Business Builder
- App Builder
- Website Builder
- Payments
- Marketing Automation
---
