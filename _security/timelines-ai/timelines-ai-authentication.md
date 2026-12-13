---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for TimelinesAI APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: TimelinesAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: TimelinesAI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: TimelinesAI
provider_slug: timelines-ai
scheme_count: 2
schemes:
- evidence: The TimelinesAI API uses Bearer token authentication. Every request must include your API token in the Authorization header.
  header: Authorization
  how_to_obtain: Sign in to TimelinesAI, go to app.timelines.ai, open API settings (Integrations → Public API) and copy the token displayed on the page.
  location: header
  name: TimelinesAI API token
  type: http-bearer
- evidence: 'All Partner API requests must be authenticated with Authorization: Bearer . Headers X-TL-Partner-Id string required The unique identifier for the partner.'
  header: Authorization
  how_to_obtain: Obtain a partner access token via the Partner authentication process, then include it as a Bearer token in the Authorization header and provide the partner identifier in the X‑TL‑Partner‑Id header.
  location: header
  name: Partner API token
  type: http-bearer
slug: timelines-ai-authentication
source_filename: timelines-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://timelines.ai/docs/authentication
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://timelines.ai/docs/authentication\nsources:\n- https://timelines.ai/docs/authentication\n- https://timelines.ai/docs/partner-api-reference/publicapi/get-public-api-token\n- https://timelines.ai/docs/partner-api-reference/publicapi/rotate-public-api-token\n- https://timelines.ai/docs/partner-api-webhook-reference/api_tokens/triggered-when-a-workspace-public-api-token-is-rotated-via-the-partner-api\ndescription: Authentication methods for TimelinesAI APIs\nschemes:\n- type: http-bearer\n  name: TimelinesAI API token\n  evidence: The TimelinesAI API uses Bearer token authentication. Every request must include your API token in the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in to TimelinesAI, go to app.timelines.ai, open API settings (Integrations → Public API) and copy the token displayed on\n    the page.\n- type: http-bearer\n\
  \  name: Partner API token\n  evidence: 'All Partner API requests must be authenticated with Authorization: Bearer . Headers X-TL-Partner-Id string required The unique identifier\n    for the partner.'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a partner access token via the Partner authentication process, then include it as a Bearer token in the Authorization\n    header and provide the partner identifier in the X‑TL‑Partner‑Id header.\nnote: No OAuth2 flows are documented for TimelinesAI.\ndocs: https://timelines.ai/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/timelines-ai/authentication/timelines-ai-authentication.yml
summary_line: 2 schemes
tags:
- WhatsApp
- CRM Integration
- Shared Inbox
- Call Recording
- AI Automation
- Mass Messaging
- Sales Tools
---
