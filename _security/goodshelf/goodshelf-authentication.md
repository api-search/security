---
anonymous_access: false
api_key_in: []
api_specs:
- filename: goodshelf-carts-api-openapi.yml
  format: yaml
  label: Goodshelf Carts API
  slug: goodshelf-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodshelf/openapi/goodshelf-carts-api-openapi.yml
- filename: goodshelf-catalog-api-openapi.yml
  format: yaml
  label: Goodshelf Catalog API
  slug: goodshelf-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodshelf/openapi/goodshelf-catalog-api-openapi.yml
- filename: goodshelf-checkout-sessions-api-openapi.yml
  format: yaml
  label: Goodshelf Checkout Sessions API
  slug: goodshelf-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodshelf/openapi/goodshelf-checkout-sessions-api-openapi.yml
- filename: goodshelf-orders-api-openapi.yml
  format: yaml
  label: Goodshelf Orders API
  slug: goodshelf-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodshelf/openapi/goodshelf-orders-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Goodshelf Authentication
name_suffix: Authentication
oauth_flows: []
overview: Goodshelf declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Goodshelf
provider_slug: goodshelf
scheme_count: 3
schemes:
- description: Goodshelf's agent guide documents no API key, account or OAuth credential for the UCP endpoint or the compare API. It asks agents to identify themselves in the User-Agent header.
  evidence: 'https://goodshelf.com/agents: "Please identify your agent in the User-Agent header."'
  name: Unauthenticated agent access
  type: none-documented
- description: Agent payment on complete_checkout uses a Stripe shared payment token; card details stay with Stripe.
  evidence: 'https://goodshelf.com/agents: "complete it with a Stripe shared payment token (the com.stripe.payments handler listed in the UCP profile)"'
  name: Stripe shared payment token (com.stripe.payments)
  type: payment-token
- description: The UCP REST contract defines optional Authorization, X-API-Key and HTTP message-signature (Signature, Signature-Input, Content-Digest) header parameters; it declares no securitySchemes and Goodshelf does not document requiring any of them.
  evidence: openapi/goodshelf-openapi.yml components.parameters (authorization, x_api_key, signature, signature_input, content_digest; all required:false)
  name: UCP contract header options
  type: optional-headers-in-contract
slug: goodshelf-authentication
source_filename: goodshelf-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://goodshelf.com/agents\ndocs: https://goodshelf.com/agents\ncontract: openapi/goodshelf-openapi.yml\nschemes:\n- type: none-documented\n  name: Unauthenticated agent access\n  description: Goodshelf's agent guide documents no API key, account or OAuth credential for the UCP endpoint or the compare API. It asks agents to identify themselves in the User-Agent header.\n  evidence: 'https://goodshelf.com/agents: \"Please identify your agent in the User-Agent header.\"'\n- type: payment-token\n  name: Stripe shared payment token (com.stripe.payments)\n  description: Agent payment on complete_checkout uses a Stripe shared payment token; card details stay with Stripe.\n  evidence: 'https://goodshelf.com/agents: \"complete it with a Stripe shared payment token (the com.stripe.payments handler listed in the UCP profile)\"'\n- type: optional-headers-in-contract\n  name: UCP contract header options\n  description: The UCP REST contract\
  \ defines optional Authorization, X-API-Key and HTTP message-signature (Signature, Signature-Input, Content-Digest) header parameters; it declares no securitySchemes and Goodshelf does not document requiring any of them.\n  evidence: openapi/goodshelf-openapi.yml components.parameters (authorization, x_api_key, signature, signature_input, content_digest; all required:false)\n"
source_yaml_url: https://artifacts.apis.io/goodshelf/authentication/goodshelf-authentication.yml
summary_line: 3 schemes
tags:
- Company
- E-Commerce
- Retail
- Shopping
- AI Agents
- Agentic Commerce
- Product Recommendations
- Universal Commerce Protocol
---
