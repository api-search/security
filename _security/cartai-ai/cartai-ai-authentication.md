---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cartai-ai-openapi.yml
  format: yaml
  label: CartAI API
  slug: cartai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cartai-ai/openapi/cartai-ai-openapi.yml
auth_types: []
description: CartAI uses an API key for authentication.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: CartAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: CartAI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: CartAI
provider_slug: cartai-ai
scheme_count: 1
schemes:
- evidence: Every request must include your API key in the request header.
  name: x-api-key
  type: apiKey
slug: cartai-ai-authentication
source_filename: cartai-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.cartai.ai/reference/credential_storage_session.md
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.cartai.ai/reference/credential_storage_session.md\nsources:\n- https://docs.cartai.ai/reference/credential_storage_session.md\n- https://docs.cartai.ai/reference/get_payment_credentials.md\n- https://docs.cartai.ai/reference/credential_storage_session\n- https://docs.cartai.ai/reference/get_payment_credentials\ndescription: CartAI uses an API key for authentication.\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: Every request must include your API key in the request header.\nnote: No other authentication methods (OAuth2, http-bearer, etc.) are documented on the provided pages.\ndocs: https://docs.cartai.ai/reference/credential_storage_session.md\n"
source_yaml_url: https://artifacts.apis.io/cartai-ai/authentication/cartai-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Payments
- Automation
- E-Commerce
- Checkout
- Agentic Commerce
- MCP
---
