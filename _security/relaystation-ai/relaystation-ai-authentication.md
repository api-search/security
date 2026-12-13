---
anonymous_access: false
api_key_in: []
api_specs:
- filename: relaystation-ai-account-api-openapi.yml
  format: yaml
  label: relaystation-ai Account API
  slug: relaystation-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-account-api-openapi.yml
- filename: relaystation-ai-auth-api-openapi.yml
  format: yaml
  label: relaystation-ai Auth API
  slug: relaystation-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-auth-api-openapi.yml
- filename: relaystation-ai-baton-api-openapi.yml
  format: yaml
  label: relaystation-ai Baton API
  slug: relaystation-ai-baton-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-baton-api-openapi.yml
- filename: relaystation-ai-baton-pricing-api-openapi.yml
  format: yaml
  label: relaystation-ai Baton Pricing API
  slug: relaystation-ai-baton-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-baton-pricing-api-openapi.yml
- filename: relaystation-ai-baton-trust-api-openapi.yml
  format: yaml
  label: relaystation-ai Baton Trust API
  slug: relaystation-ai-baton-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-baton-trust-api-openapi.yml
- filename: relaystation-ai-bridge-api-openapi.yml
  format: yaml
  label: relaystation-ai Bridge API
  slug: relaystation-ai-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-bridge-api-openapi.yml
- filename: relaystation-ai-contracts-api-openapi.yml
  format: yaml
  label: relaystation-ai Contracts API
  slug: relaystation-ai-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-contracts-api-openapi.yml
- filename: relaystation-ai-cputools-api-openapi.yml
  format: yaml
  label: relaystation-ai Cputools API
  slug: relaystation-ai-cputools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-cputools-api-openapi.yml
- filename: relaystation-ai-discovery-api-openapi.yml
  format: yaml
  label: relaystation-ai Discovery API
  slug: relaystation-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-discovery-api-openapi.yml
- filename: relaystation-ai-docai-api-openapi.yml
  format: yaml
  label: relaystation-ai Docai API
  slug: relaystation-ai-docai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-docai-api-openapi.yml
- filename: relaystation-ai-esigndoc-api-openapi.yml
  format: yaml
  label: relaystation-ai Esigndoc API
  slug: relaystation-ai-esigndoc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-esigndoc-api-openapi.yml
- filename: relaystation-ai-idverify-api-openapi.yml
  format: yaml
  label: relaystation-ai Idverify API
  slug: relaystation-ai-idverify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-idverify-api-openapi.yml
- filename: relaystation-ai-llm-api-openapi.yml
  format: yaml
  label: relaystation-ai LLM API
  slug: relaystation-ai-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-llm-api-openapi.yml
- filename: relaystation-ai-location-api-openapi.yml
  format: yaml
  label: relaystation-ai Location API
  slug: relaystation-ai-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-location-api-openapi.yml
- filename: relaystation-ai-screening-api-openapi.yml
  format: yaml
  label: relaystation-ai Screening API
  slug: relaystation-ai-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-screening-api-openapi.yml
- filename: relaystation-ai-vision-api-openapi.yml
  format: yaml
  label: relaystation-ai Vision API
  slug: relaystation-ai-vision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-vision-api-openapi.yml
- filename: relaystation-ai-webhooks-api-openapi.yml
  format: yaml
  label: relaystation-ai Webhooks API
  slug: relaystation-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods as documented
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: relaystation-ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: relaystation-ai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: relaystation-ai
provider_slug: relaystation-ai
scheme_count: 1
schemes:
- evidence: 'Calls: the HTTP API (send the key as Authorization: Bearer rs_live_... ) or an MCP client.'
  header: Authorization
  location: header
  name: API key (rs_live_)
  type: http-bearer
slug: relaystation-ai-authentication
source_filename: relaystation-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://relaystation.ai/docs/authentication
source_yaml: "generated: '2026-10-31'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://relaystation.ai/docs/authentication\nsources:\n- https://relaystation.ai/docs/authentication\n- https://relaystation.ai/docs/tokens\n- https://relaystation.ai/docs/tokens.md\n- https://relaystation.ai/docs/quickstart\ndescription: Authentication methods as documented\nschemes:\n- type: http-bearer\n  name: API key (rs_live_)\n  evidence: 'Calls: the HTTP API (send the key as Authorization: Bearer rs_live_... ) or an MCP client.'\n  location: header\n  header: Authorization\nnote: OAuth flow URLs and scopes are not provided on the pages; therefore OAuth details are absent. 1 extracted row(s) were dropped because their\n  quote was not on the page.\ndocs: https://relaystation.ai/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/relaystation-ai/authentication/relaystation-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Data-Relay
- Real-Time
- Cloud
---
