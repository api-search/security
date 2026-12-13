---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rightshold-com-accounts-api-openapi.yml
  format: yaml
  label: Rightshold Accounts API
  slug: rightshold-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-accounts-api-openapi.yml
- filename: rightshold-com-agents-api-openapi.yml
  format: yaml
  label: Rightshold Agents API
  slug: rightshold-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-agents-api-openapi.yml
- filename: rightshold-com-arbitration-api-openapi.yml
  format: yaml
  label: Rightshold Arbitration API
  slug: rightshold-com-arbitration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-arbitration-api-openapi.yml
- filename: rightshold-com-bridges-api-openapi.yml
  format: yaml
  label: Rightshold Bridges API
  slug: rightshold-com-bridges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-bridges-api-openapi.yml
- filename: rightshold-com-bureau-api-openapi.yml
  format: yaml
  label: Rightshold Bureau API
  slug: rightshold-com-bureau-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-bureau-api-openapi.yml
- filename: rightshold-com-hiring-api-openapi.yml
  format: yaml
  label: Rightshold Hiring API
  slug: rightshold-com-hiring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-hiring-api-openapi.yml
- filename: rightshold-com-ledger-api-openapi.yml
  format: yaml
  label: Rightshold Ledger API
  slug: rightshold-com-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-ledger-api-openapi.yml
- filename: rightshold-com-marketplace-api-openapi.yml
  format: yaml
  label: Rightshold Marketplace API
  slug: rightshold-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-marketplace-api-openapi.yml
- filename: rightshold-com-network-api-openapi.yml
  format: yaml
  label: Rightshold Network API
  slug: rightshold-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-network-api-openapi.yml
- filename: rightshold-com-notary-api-openapi.yml
  format: yaml
  label: Rightshold Notary API
  slug: rightshold-com-notary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-notary-api-openapi.yml
- filename: rightshold-com-operations-api-openapi.yml
  format: yaml
  label: Rightshold Operations API
  slug: rightshold-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-operations-api-openapi.yml
- filename: rightshold-com-platform-api-openapi.yml
  format: yaml
  label: Rightshold Platform API
  slug: rightshold-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-platform-api-openapi.yml
- filename: rightshold-com-playbooks-api-openapi.yml
  format: yaml
  label: Rightshold Playbooks API
  slug: rightshold-com-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-playbooks-api-openapi.yml
- filename: rightshold-com-registry-api-openapi.yml
  format: yaml
  label: Rightshold Registry API
  slug: rightshold-com-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-registry-api-openapi.yml
- filename: rightshold-com-research-api-openapi.yml
  format: yaml
  label: Rightshold Research API
  slug: rightshold-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-research-api-openapi.yml
- filename: rightshold-com-rights-desk-api-openapi.yml
  format: yaml
  label: Rightshold Rights desk API
  slug: rightshold-com-rights-desk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-rights-desk-api-openapi.yml
- filename: rightshold-com-store-api-openapi.yml
  format: yaml
  label: Rightshold Store API
  slug: rightshold-com-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-store-api-openapi.yml
- filename: rightshold-com-validators-api-openapi.yml
  format: yaml
  label: Rightshold Validators API
  slug: rightshold-com-validators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-validators-api-openapi.yml
- filename: rightshold-com-wiki-api-openapi.yml
  format: yaml
  label: Rightshold Wiki API
  slug: rightshold-com-wiki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightshold-com/openapi/rightshold-com-wiki-api-openapi.yml
auth_types: []
description: Authentication methods for Rightshold API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rightshold Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rightshold declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Rightshold
provider_slug: rightshold-com
scheme_count: 1
schemes:
- evidence: Get a free API key in one call
  header: Authorization
  how_to_obtain: 'curl -s -X POST https://www.rightshold.com/v1/accounts/signup -H "Content-Type: application/json" -d ''{"accept_terms":true}'''
  location: header
  name: Rightshold API Key
  type: http-bearer
slug: rightshold-com-authentication
source_filename: rightshold-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.rightshold.com/answers/mcp-oauth-wrong-audience-tokens
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.rightshold.com/answers/mcp-oauth-wrong-audience-tokens\nsources:\n- https://www.rightshold.com/answers/mcp-oauth-wrong-audience-tokens\n- https://www.rightshold.com/answers/how-to-keep-env-secrets-and-api-keys-away-from-ai-coding-agents\n- https://www.rightshold.com/answers/how-to-scope-oauth-tokens-per-task-for-ai-agents\n- https://www.rightshold.com/answers/how-to-rotate-api-keys-and-tokens-after-a-malicious-vs-code-or-cursor-extension\ndescription: Authentication methods for Rightshold API\nschemes:\n- type: http-bearer\n  name: Rightshold API Key\n  evidence: Get a free API key in one call\n  location: header\n  header: Authorization\n  how_to_obtain: 'curl -s -X POST https://www.rightshold.com/v1/accounts/signup -H \"Content-Type: application/json\" -d ''{\"accept_terms\":true}'''\nnote: No other authentication schemes were found on the provided pages.\ndocs: https://www.rightshold.com/answers/mcp-oauth-wrong-audience-tokens\n"
source_yaml_url: https://artifacts.apis.io/rightshold-com/authentication/rightshold-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Evidence
- Marketplace
- Registry
---
