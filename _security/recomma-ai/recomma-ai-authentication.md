---
anonymous_access: false
api_key_in: []
api_specs:
- filename: recomma-ai-action-api-openapi.yml
  format: yaml
  label: Recomma Action API
  slug: recomma-ai-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-action-api-openapi.yml
- filename: recomma-ai-agent-api-openapi.yml
  format: yaml
  label: Recomma Agent API
  slug: recomma-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-agent-api-openapi.yml
- filename: recomma-ai-billing-api-openapi.yml
  format: yaml
  label: Recomma Billing API
  slug: recomma-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-billing-api-openapi.yml
- filename: recomma-ai-brand-api-openapi.yml
  format: yaml
  label: Recomma Brand API
  slug: recomma-ai-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-brand-api-openapi.yml
- filename: recomma-ai-chat-api-openapi.yml
  format: yaml
  label: Recomma Chat API
  slug: recomma-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-chat-api-openapi.yml
- filename: recomma-ai-impact-api-openapi.yml
  format: yaml
  label: Recomma Impact API
  slug: recomma-ai-impact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-impact-api-openapi.yml
- filename: recomma-ai-keyword-api-openapi.yml
  format: yaml
  label: Recomma Keyword API
  slug: recomma-ai-keyword-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-keyword-api-openapi.yml
- filename: recomma-ai-overview-api-openapi.yml
  format: yaml
  label: Recomma Overview API
  slug: recomma-ai-overview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-overview-api-openapi.yml
- filename: recomma-ai-project-api-openapi.yml
  format: yaml
  label: Recomma Project API
  slug: recomma-ai-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-project-api-openapi.yml
- filename: recomma-ai-prompt-api-openapi.yml
  format: yaml
  label: Recomma Prompt API
  slug: recomma-ai-prompt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-prompt-api-openapi.yml
- filename: recomma-ai-referral-api-openapi.yml
  format: yaml
  label: Recomma Referral API
  slug: recomma-ai-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-referral-api-openapi.yml
- filename: recomma-ai-site-api-openapi.yml
  format: yaml
  label: Recomma Site API
  slug: recomma-ai-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-site-api-openapi.yml
- filename: recomma-ai-source-api-openapi.yml
  format: yaml
  label: Recomma Source API
  slug: recomma-ai-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-source-api-openapi.yml
- filename: recomma-ai-watch-api-openapi.yml
  format: yaml
  label: Recomma Watch API
  slug: recomma-ai-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-watch-api-openapi.yml
auth_types: []
description: Authentication for Recomma REST API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Recomma Authentication
name_suffix: Authentication
oauth_flows: []
overview: Recomma declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Recomma
provider_slug: recomma-ai
scheme_count: 2
schemes:
- evidence: Make a key in Settings → Connect AI → API keys and send it as a bearer token.
  header: Authorization
  how_to_obtain: Create an API key in Settings → Connect AI → API keys.
  name: Bearer token
  type: http-bearer
- evidence: x-api-key works too.
  header: x-api-key
  how_to_obtain: Create an API key in Settings → Connect AI → API keys.
  name: x-api-key
  type: apiKey
slug: recomma-ai-authentication
source_filename: recomma-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.recomma.ai/reference/api
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.recomma.ai/reference/api\nsources:\n- https://docs.recomma.ai/reference/api\n- https://docs.recomma.ai/quickstart\ndescription: Authentication for Recomma REST API\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Make a key in Settings → Connect AI → API keys and send it as a bearer token.\n  header: Authorization\n  how_to_obtain: Create an API key in Settings → Connect AI → API keys.\n- type: apiKey\n  name: x-api-key\n  evidence: x-api-key works too.\n  header: x-api-key\n  how_to_obtain: Create an API key in Settings → Connect AI → API keys.\nnote: No OAuth2 or other authentication methods are documented.\ndocs: https://docs.recomma.ai/reference/api\n"
source_yaml_url: https://artifacts.apis.io/recomma-ai/authentication/recomma-ai-authentication.yml
summary_line: 2 schemes
tags:
- AI Search
- Brand Visibility
- SEO
---
