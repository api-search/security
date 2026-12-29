---
anonymous_access: false
api_key_in: []
api_specs:
- filename: qulture-io-account-api-openapi.yml
  format: yaml
  label: Qulture Studio Account API
  slug: qulture-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qulture-io/openapi/qulture-io-account-api-openapi.yml
- filename: qulture-io-billing-api-openapi.yml
  format: yaml
  label: Qulture Studio Billing API
  slug: qulture-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qulture-io/openapi/qulture-io-billing-api-openapi.yml
- filename: qulture-io-catalog-api-openapi.yml
  format: yaml
  label: Qulture Studio Catalog API
  slug: qulture-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qulture-io/openapi/qulture-io-catalog-api-openapi.yml
- filename: qulture-io-characters-api-openapi.yml
  format: yaml
  label: Qulture Studio Characters API
  slug: qulture-io-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qulture-io/openapi/qulture-io-characters-api-openapi.yml
- filename: qulture-io-director-api-openapi.yml
  format: yaml
  label: Qulture Studio Director API
  slug: qulture-io-director-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qulture-io/openapi/qulture-io-director-api-openapi.yml
- filename: qulture-io-editor-api-openapi.yml
  format: yaml
  label: Qulture Studio Editor API
  slug: qulture-io-editor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qulture-io/openapi/qulture-io-editor-api-openapi.yml
- filename: qulture-io-images-api-openapi.yml
  format: yaml
  label: Qulture Studio Images API
  slug: qulture-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qulture-io/openapi/qulture-io-images-api-openapi.yml
- filename: qulture-io-recaps-api-openapi.yml
  format: yaml
  label: Qulture Studio Recaps API
  slug: qulture-io-recaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qulture-io/openapi/qulture-io-recaps-api-openapi.yml
- filename: qulture-io-sharing-api-openapi.yml
  format: yaml
  label: Qulture Studio Sharing API
  slug: qulture-io-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qulture-io/openapi/qulture-io-sharing-api-openapi.yml
- filename: qulture-io-sound-api-openapi.yml
  format: yaml
  label: Qulture Studio Sound API
  slug: qulture-io-sound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qulture-io/openapi/qulture-io-sound-api-openapi.yml
- filename: qulture-io-uploads-api-openapi.yml
  format: yaml
  label: Qulture Studio Uploads API
  slug: qulture-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qulture-io/openapi/qulture-io-uploads-api-openapi.yml
- filename: qulture-io-videos-api-openapi.yml
  format: yaml
  label: Qulture Studio Videos API
  slug: qulture-io-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qulture-io/openapi/qulture-io-videos-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Qulture Studio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Qulture Studio secures its APIs with http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Qulture Studio
provider_slug: qulture-io
scheme_count: 3
schemes:
- bearerFormat: qk_live_…
  description: 'Send `Authorization: Bearer qk_live_…`. Create keys in the Console: https://open.qulture.io/console.'
  key_format: Keys look like qk_live_ followed by 40 letters and numbers.
  max_active_keys: 10
  name: ApiKey
  restrictions: 'Calls that aren''t allowed return 403 developer_scope_denied . Not allowed with a key: Top-ups and billing settings, buying plans or credits, posting to the Qulture feed, Qulture Avatars sharing and approvals, managing keys, any non-Studio Qulture API'
  revocation: If a key leaks, revoke it in the Console — it stops working immediately — and create a new one.
  scheme: bearer
  sources:
  - openapi/qulture-io-openapi.yml
  - https://open.qulture.io/docs/authentication
  type: http
- description: 'The signed-in Qulture dashboard session (used by the Console). Not an API key: API keys get 403 `developer_scope_denied` here.'
  name: Session
  scheme: bearer
  sources:
  - openapi/qulture-io-openapi.yml
  type: http
- applies_to: https://www.qulture.io/mcp
  description: Sign-in is OAuth 2.1 with PKCE and dynamic client registration — paste the URL and the client opens Qulture to sign in.
  name: MCP connector OAuth
  note: Applies to the MCP connector only, not to api.qulture.io. The connector creates a connector key the user can revoke in the Console.
  sources:
  - https://open.qulture.io/llms-full.txt
  type: oauth2
slug: qulture-io-authentication
source_filename: qulture-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://open.qulture.io/docs/authentication\ndocs: https://open.qulture.io/docs/authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: qk_live_…\n  description: 'Send `Authorization: Bearer qk_live_…`. Create keys in the Console: https://open.qulture.io/console.'\n  key_format: Keys look like qk_live_ followed by 40 letters and numbers.\n  max_active_keys: 10\n  revocation: If a key leaks, revoke it in the Console — it stops working immediately — and create a new one.\n  restrictions: 'Calls that aren''t allowed return 403 developer_scope_denied . Not allowed with a key: Top-ups and billing settings, buying plans or credits, posting to the Qulture feed, Qulture Avatars sharing and approvals, managing keys, any non-Studio Qulture API'\n  sources:\n  - openapi/qulture-io-openapi.yml\n  - https://open.qulture.io/docs/authentication\n- name: Session\n  type: http\n\
  \  scheme: bearer\n  description: 'The signed-in Qulture dashboard session (used by the Console). Not an API key: API keys get 403 `developer_scope_denied` here.'\n  sources:\n  - openapi/qulture-io-openapi.yml\n- name: MCP connector OAuth\n  type: oauth2\n  applies_to: https://www.qulture.io/mcp\n  description: 'Sign-in is OAuth 2.1 with PKCE and dynamic client registration — paste the URL and the client opens Qulture to sign in.'\n  note: Applies to the MCP connector only, not to api.qulture.io. The connector creates a connector key the user can revoke in the Console.\n  sources:\n  - https://open.qulture.io/llms-full.txt\nwebhook_signing:\n  header: Qulture-Signature\n  algorithm: HMAC-SHA256\n  description: The Qulture-Signature header is t=<unix time>,v1=<signature> , where the signature is the hex HMAC-SHA256 of <t>.<raw body> with your secret.\n  secret_prefix: whsec_\n  replay_window: reject timestamps older than 5 minutes\n  rotation: For 24 hours after you rotate, every webhook\
  \ carries two signatures\n  source: https://open.qulture.io/docs/webhooks\n"
source_yaml_url: https://artifacts.apis.io/qulture-io/authentication/qulture-io-authentication.yml
summary_line: http · 3 schemes
tags:
- Company
- AI Video
- Video Generation
- Image Generation
- Generative AI
- MCP
- Webhooks
---
