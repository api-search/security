---
anonymous_access: false
api_key_in: []
api_specs:
- filename: storerouter-ai-brands-api-openapi.yml
  format: yaml
  label: StoreRouter Brands API
  slug: storerouter-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storerouter-ai/openapi/storerouter-ai-brands-api-openapi.yml
- filename: storerouter-ai-platform-catalog-api-api-openapi.yml
  format: yaml
  label: StoreRouter Platform Catalog API
  slug: storerouter-ai-platform-catalog-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storerouter-ai/openapi/storerouter-ai-platform-catalog-api-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: StoreRouter Authentication
name_suffix: Authentication
oauth_flows: []
overview: StoreRouter secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: StoreRouter
provider_slug: storerouter-ai
scheme_count: 2
schemes:
- bearerFormat: StoreRouter API key
  description: 'Send your Catalog partner organization API key as `Authorization: Bearer <api-key>`.'
  env_var: OCTOGEN_PLATFORM_API_KEY
  header: 'Authorization: Bearer octo_live_<your-key>'
  issued: per organization through StoreRouter Platform (API Keys page)
  key_format: octo_live_<32-hex-id>_<base64url-secret>
  name: BearerApiKey
  scheme: bearer
  sources:
  - openapi/storerouter-ai-catalog-api-openapi.yml
  type: http
- description: OAuth 2.1 with PKCE-S256 and Dynamic Client Registration against https://auth.storerouter.ai; RFC 9728 protected-resource metadata at https://mcp.dev.storerouter.ai/.well-known/oauth-protected-resource. The organization API key is also accepted as a Bearer token.
  name: MCP OAuth 2.1
  sources:
  - https://storerouter.ai/docs/mcp/overview
  surface: https://mcp.dev.storerouter.ai/mcp
  type: oauth2
slug: storerouter-ai-authentication
source_filename: storerouter-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://storerouter.ai/docs/authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: StoreRouter API key\n  description: 'Send your Catalog partner organization API key as `Authorization: Bearer <api-key>`.'\n  sources:\n  - openapi/storerouter-ai-catalog-api-openapi.yml\n  key_format: octo_live_<32-hex-id>_<base64url-secret>\n  header: 'Authorization: Bearer octo_live_<your-key>'\n  env_var: OCTOGEN_PLATFORM_API_KEY\n  issued: per organization through StoreRouter Platform (API Keys page)\n- name: MCP OAuth 2.1\n  type: oauth2\n  surface: https://mcp.dev.storerouter.ai/mcp\n  description: OAuth 2.1 with PKCE-S256 and Dynamic Client Registration against https://auth.storerouter.ai; RFC 9728 protected-resource metadata at https://mcp.dev.storerouter.ai/.well-known/oauth-protected-resource. The organization API key is also accepted as a Bearer token.\n  sources:\n\
  \  - https://storerouter.ai/docs/mcp/overview\ndocs: https://storerouter.ai/docs/authentication\nagent_credential_handoff:\n  url: https://dev.storerouter.ai/api/auth/cli/start\n  note: 'Documented in llms.txt and the agent onboarding skill: an agent prints a URL for its human to authorize in a browser and the key returns to the terminal. Not called.'\nnotes:\n- Developer API keys can search and browse every active crawled catalog and can never access merchant catalogs; Merchant keys are 403 api_key_org_type_forbidden on /v1 and use /merchant/v1.\n"
source_yaml_url: https://artifacts.apis.io/storerouter-ai/authentication/storerouter-ai-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- E-Commerce
- Product Data
- Product Search
- AI Agents
- MCP
- Catalog
- Retail
---
