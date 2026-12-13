---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ragjur-ai-alertas-api-openapi.yml
  format: yaml
  label: RAGJur Alertas API
  slug: ragjur-ai-alertas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-alertas-api-openapi.yml
- filename: ragjur-ai-busca-api-openapi.yml
  format: yaml
  label: RAGJur Busca API
  slug: ragjur-ai-busca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-busca-api-openapi.yml
- filename: ragjur-ai-classifica-o-api-openapi.yml
  format: yaml
  label: RAGJur Classificação API
  slug: ragjur-ai-classifica-o-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-classifica-o-api-openapi.yml
- filename: ragjur-ai-djen-api-openapi.yml
  format: yaml
  label: RAGJur DJEN API
  slug: ragjur-ai-djen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-djen-api-openapi.yml
- filename: ragjur-ai-ia-api-openapi.yml
  format: yaml
  label: RAGJur IA API
  slug: ragjur-ai-ia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-ia-api-openapi.yml
- filename: ragjur-ai-jurimetria-api-openapi.yml
  format: yaml
  label: RAGJur Jurimetria API
  slug: ragjur-ai-jurimetria-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-jurimetria-api-openapi.yml
- filename: ragjur-ai-sistema-api-openapi.yml
  format: yaml
  label: RAGJur Sistema API
  slug: ragjur-ai-sistema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-sistema-api-openapi.yml
auth_types: []
description: Authentication mechanisms for RAGJur API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: RAGJur Authentication
name_suffix: Authentication
oauth_flows: []
overview: RAGJur declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: RAGJur
provider_slug: ragjur-ai
scheme_count: 2
schemes:
- evidence: API key ( x-api-key )
  header: x-api-key
  how_to_obtain: Create keys in app.ragjur.ai /painel/chaves
  location: header
  name: x-api-key
  type: apiKey
- authorize_url: https://mcp.ragjur.ai/oauth/authorize
  evidence: OAuth 2.1 (conectores MCP) Claude, ChatGPT e Microsoft Copilot conectam-se em nome de cada usuário via OAuth 2.1.
  flows:
  - authorization_code
  - refresh_token
  how_to_obtain: Dynamic client registration via POST https://mcp.ragjur.ai/oauth/register
  name: OAuth 2.1
  scopes:
  - ragjur:read
  type: oauth2
slug: ragjur-ai-authentication
source_filename: ragjur-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://ragjur.ai/docs/autenticacao
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://ragjur.ai/docs/autenticacao\nsources:\n- https://ragjur.ai/docs/autenticacao\n- https://docs.ragjur.ai/docs/autenticacao\ndescription: Authentication mechanisms for RAGJur API\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: API key ( x-api-key )\n  location: header\n  header: x-api-key\n  how_to_obtain: Create keys in app.ragjur.ai /painel/chaves\n- type: oauth2\n  name: OAuth 2.1\n  evidence: OAuth 2.1 (conectores MCP) Claude, ChatGPT e Microsoft Copilot conectam-se em nome de cada usuário via OAuth 2.1.\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: https://mcp.ragjur.ai/oauth/authorize\n  scopes:\n  - ragjur:read\n  how_to_obtain: Dynamic client registration via POST https://mcp.ragjur.ai/oauth/register\ndocs: https://ragjur.ai/docs/autenticacao\n"
source_yaml_url: https://artifacts.apis.io/ragjur-ai/authentication/ragjur-ai-authentication.yml
summary_line: 2 schemes
tags:
- Legal Tech
- Artificial Intelligence
- Search
- Brazil
- Jurimetria
---
