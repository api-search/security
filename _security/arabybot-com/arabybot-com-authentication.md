---
anonymous_access: false
api_key_in: []
auth_types: []
description: ArabyBot OTP API authenticates requests using a public API key sent in the X-Public-Key HTTP header, with an optional HMAC‑SHA256 signature.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ArabyBot Authentication
name_suffix: Authentication
oauth_flows: []
overview: ArabyBot declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ArabyBot
provider_slug: arabybot-com
scheme_count: 1
schemes:
- evidence: المصادقة بمفتاح عام في ترويسة X-Public-Key، وتوقيع اختياري HMAC‑SHA256 بالسر.
  header: X-Public-Key
  how_to_obtain: Create an OTP application in the ArabyBot dashboard to receive a public key (starts with "ab_otp_") and a secret (starts with "sk_otp_").
  location: header
  name: X-Public-Key
  type: apiKey
slug: arabybot-com-authentication
source_filename: arabybot-com-authentication.yml
source_heading: Authentication Profile
source_url: https://arabybot.com/guides/whatsapp-otp-pricing
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://arabybot.com/guides/whatsapp-otp-pricing\nsources:\n- https://arabybot.com/guides/whatsapp-otp-pricing\n- https://arabybot.com/guides/whatsapp-otp-api\n- https://arabybot.com/guides/store-shipping-companies\n- https://arabybot.com/guides/auto-comment-bot\ndescription: ArabyBot OTP API authenticates requests using a public API key sent in the X-Public-Key HTTP header, with an optional HMAC‑SHA256\n  signature.\nschemes:\n- type: apiKey\n  name: X-Public-Key\n  evidence: المصادقة بمفتاح عام في ترويسة X-Public-Key، وتوقيع اختياري HMAC‑SHA256 بالسر.\n  location: header\n  header: X-Public-Key\n  how_to_obtain: Create an OTP application in the ArabyBot dashboard to receive a public key (starts with \"ab_otp_\") and a secret (starts with\n    \"sk_otp_\").\nnote: No OAuth2, HTTP‑basic, JWT, HMAC‑only, MTLS, or other authentication schemes are documented on the provided pages.\n\
  docs: https://arabybot.com/guides/whatsapp-otp-pricing\n"
source_yaml_url: https://artifacts.apis.io/arabybot-com/authentication/arabybot-com-authentication.yml
summary_line: 1 scheme
tags:
- Messaging
- Artificial Intelligence
- WhatsApp
- Instagram
- Facebook Messenger
- TikTok
- E-Commerce
---
