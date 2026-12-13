---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: productindex-ai-attribution-api-openapi.yml
  format: yaml
  label: ProductIndex Attribution API
  slug: productindex-ai-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-attribution-api-openapi.yml
- filename: productindex-ai-c-api-openapi.yml
  format: yaml
  label: ProductIndex C API
  slug: productindex-ai-c-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-c-api-openapi.yml
- filename: productindex-ai-offers-api-openapi.yml
  format: yaml
  label: ProductIndex Offers API
  slug: productindex-ai-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-offers-api-openapi.yml
- filename: productindex-ai-org-api-openapi.yml
  format: yaml
  label: ProductIndex Org API
  slug: productindex-ai-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-org-api-openapi.yml
- filename: productindex-ai-p-api-openapi.yml
  format: yaml
  label: ProductIndex P API
  slug: productindex-ai-p-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-p-api-openapi.yml
- filename: productindex-ai-search-api-openapi.yml
  format: yaml
  label: ProductIndex Search API
  slug: productindex-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-search-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: ProductIndex Authentication
name_suffix: Authentication
oauth_flows: []
overview: ProductIndex secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ProductIndex
provider_slug: productindex-ai
scheme_count: 3
schemes:
- description: 'RFC 9421 HTTP Message Signature with Ed25519, ProductIndex profile (full recipe and a tested Node implementation: https://productindex.ai/docs/developers#dev-sales-reporting). Headers: `Content-Digest: sha-256=:<base64 SHA-256 of the body>:`, `Signature-Input: pi=("@method" "@authority" "@path" "@query" "content-digest");created=<unix>;expires=<unix>;nonce="<22 base64url chars>";keyid="<kid>";alg='
  name: integrationSignature
  scheme: signature
  sources:
  - openapi/productindex-ai-openapi.json
  type: http
- description: Browser session cookie from signing in at /auth/signin, for a producer account (accountType='producer'). Served as "__Secure-authjs.session-token" over HTTPS. Not directly obtainable by a pure API/agent client — this auth mode is for the dashboard's own fetch() calls and the human-driven signup/verification flow, not for third-party integrations. Third-party/agent integrations should use producerB
  in: cookie
  name: producerSession
  parameter: authjs.session-token
  sources:
  - openapi/productindex-ai-openapi.json
  type: apiKey
- description: Shopify-plugin producer link token (issued via the Shopify OAuth/link flow, validated with validateShopifyLinkToken). Only accepted on routes built on resolveProducerAuth — not every producer route supports this; register.ts and ucp-check.ts are session-only.
  name: producerBearerToken
  scheme: bearer
  sources:
  - openapi/productindex-ai-openapi.json
  type: http
slug: productindex-ai-authentication
source_filename: productindex-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/productindex-ai-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: integrationSignature\n  type: http\n  scheme: signature\n  description: 'RFC 9421 HTTP Message Signature with Ed25519, ProductIndex profile (full recipe\n    and a tested Node implementation: https://productindex.ai/docs/developers#dev-sales-reporting).\n    Headers: `Content-Digest: sha-256=:<base64 SHA-256 of the body>:`, `Signature-Input: pi=(\"@method\"\n    \"@authority\" \"@path\" \"@query\" \"content-digest\");created=<unix>;expires=<unix>;nonce=\"<22\n    base64url chars>\";keyid=\"<kid>\";alg='\n  sources:\n  - openapi/productindex-ai-openapi.json\n- name: producerSession\n  type: apiKey\n  in: cookie\n  parameter: authjs.session-token\n  description: Browser session cookie from signing in at /auth/signin, for a producer account\n    (accountType='producer'). Served as \"__Secure-authjs.session-token\"\
  \ over HTTPS. Not directly\n    obtainable by a pure API/agent client — this auth mode is for the dashboard's own fetch()\n    calls and the human-driven signup/verification flow, not for third-party integrations. Third-party/agent\n    integrations should use producerB\n  sources:\n  - openapi/productindex-ai-openapi.json\n- name: producerBearerToken\n  type: http\n  scheme: bearer\n  description: Shopify-plugin producer link token (issued via the Shopify OAuth/link flow, validated\n    with validateShopifyLinkToken). Only accepted on routes built on resolveProducerAuth — not\n    every producer route supports this; register.ts and ucp-check.ts are session-only.\n  sources:\n  - openapi/productindex-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/productindex-ai/authentication/productindex-ai-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Marketplace
- Artificial Intelligence
- E-Commerce
- Product Discovery
- Agents
---
