---
anonymous_access: true
api_key_in: []
api_specs:
- filename: mooninc-ai-check-api-openapi.yml
  format: yaml
  label: Moon Inc. Check API
  slug: mooninc-ai-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-check-api-openapi.yml
- filename: mooninc-ai-commerce-api-openapi.yml
  format: yaml
  label: Moon Inc. Commerce API
  slug: mooninc-ai-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-commerce-api-openapi.yml
- filename: mooninc-ai-health-api-openapi.yml
  format: yaml
  label: Moon Inc. Health API
  slug: mooninc-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-health-api-openapi.yml
- filename: mooninc-ai-names-api-openapi.yml
  format: yaml
  label: Moon Inc. Names API
  slug: mooninc-ai-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-names-api-openapi.yml
- filename: mooninc-ai-prices-api-openapi.yml
  format: yaml
  label: Moon Inc. Prices API
  slug: mooninc-ai-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-prices-api-openapi.yml
- filename: mooninc-ai-suggest-api-openapi.yml
  format: yaml
  label: Moon Inc. Suggest API
  slug: mooninc-ai-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-suggest-api-openapi.yml
- filename: mooninc-ai-tools-api-openapi.yml
  format: yaml
  label: Moon Inc. Tools API
  slug: mooninc-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-tools-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Moon Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: Moon Inc. declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Moon Inc.
provider_slug: mooninc-ai
scheme_count: 3
schemes:
- description: The free GET endpoints and the remote MCP server at /mcp need no key or account.
  evidence: 'Price: free ($0), up to 60 requests per minute and 50 domains per request. No key or account is needed.'
  name: anonymous
  source: https://domainintelligence.mooninc.ai/integrations
  type: none
- description: The Pro subscription includes an API key with higher limits (600 checks per minute, 200 domains per request). It is created or replaced from the private Pro page. Where the key goes in a request is not documented on the pages read, and the OpenAPI document does not declare it.
  evidence: API key with higher limits 600 checks per minute and 200 domains per request for your scripts, agents and tools.
  location: null
  name: pro-api-key
  source: https://domainintelligence.mooninc.ai/pro
  type: apiKey
- description: Paid bulk-check uses x402 v2 (HTTP). The server answers 402 and the client retries with a PAYMENT-SIGNATURE header. Production payments are disabled; the sandbox at /api/v1/sandbox/paid/bulk-check runs on test network eip155:84532.
  evidence: 'Sandbox: POST /api/v1/sandbox/paid/bulk-check with {"domains":["a.com"]} , answer the 402 with a PAYMENT-SIGNATURE (see /api/v1/sandbox/paid/sign ).'
  name: x402
  source: https://domainintelligence.mooninc.ai/agent-commerce
  type: x402-payment
slug: mooninc-ai-authentication
source_filename: mooninc-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://domainintelligence.mooninc.ai/llms.txt\n- https://domainintelligence.mooninc.ai/integrations\n- https://domainintelligence.mooninc.ai/pro\n- https://domainintelligence.mooninc.ai/agent-commerce\n- https://domainintelligence.mooninc.ai/openapi.json\ndocs: https://domainintelligence.mooninc.ai/integrations\nsummary: The free API needs no authentication. llms.txt says \"No API key, no account\", and the MCP server is described as \"streamable HTTP, no authentication\". The OpenAPI document declares no securitySchemes. Pro sells an API key with higher limits, but the pages read do not document how the key is sent (header or parameter). The paid bulk-check endpoint uses x402 payment (PAYMENT-SIGNATURE), not credentials, and is simulation-only today.\nschemes:\n- type: none\n  name: anonymous\n  description: The free GET endpoints and the remote MCP server at /mcp need no key or account.\n  evidence: \"Price: free ($0),\
  \ up to 60 requests per minute and 50 domains per request. No key or account is needed.\"\n  source: https://domainintelligence.mooninc.ai/integrations\n- type: apiKey\n  name: pro-api-key\n  description: The Pro subscription includes an API key with higher limits (600 checks per minute, 200 domains per request). It is created or replaced from the private Pro page. Where the key goes in a request is not documented on the pages read, and the OpenAPI document does not declare it.\n  location: null\n  evidence: \"API key with higher limits 600 checks per minute and 200 domains per request for your scripts, agents and tools.\"\n  source: https://domainintelligence.mooninc.ai/pro\n- type: x402-payment\n  name: x402\n  description: \"Paid bulk-check uses x402 v2 (HTTP). The server answers 402 and the client retries with a PAYMENT-SIGNATURE header. Production payments are disabled; the sandbox at /api/v1/sandbox/paid/bulk-check runs on test network eip155:84532.\"\n  evidence: \"Sandbox: POST\
  \ /api/v1/sandbox/paid/bulk-check with {\\\"domains\\\":[\\\"a.com\\\"]} , answer the 402 with a PAYMENT-SIGNATURE (see /api/v1/sandbox/paid/sign ).\"\n  source: https://domainintelligence.mooninc.ai/agent-commerce\n"
source_yaml_url: https://artifacts.apis.io/mooninc-ai/authentication/mooninc-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Domains
- Domain Availability
- DNS
- MCP
- Artificial Intelligence
- Technology Studio
---
