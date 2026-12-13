---
anonymous_access: false
api_key_in: []
api_specs:
- filename: serp-agent-com-accounts-api-openapi.yml
  format: yaml
  label: SERP Agent Accounts API
  slug: serp-agent-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-accounts-api-openapi.yml
- filename: serp-agent-com-api-keys-api-openapi.yml
  format: yaml
  label: SERP Agent API keys API
  slug: serp-agent-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-api-keys-api-openapi.yml
- filename: serp-agent-com-articles-api-openapi.yml
  format: yaml
  label: SERP Agent Articles API
  slug: serp-agent-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-articles-api-openapi.yml
- filename: serp-agent-com-audits-api-openapi.yml
  format: yaml
  label: SERP Agent Audits API
  slug: serp-agent-com-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-audits-api-openapi.yml
- filename: serp-agent-com-billing-api-openapi.yml
  format: yaml
  label: SERP Agent Billing API
  slug: serp-agent-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-billing-api-openapi.yml
- filename: serp-agent-com-conversions-api-openapi.yml
  format: yaml
  label: SERP Agent Conversions API
  slug: serp-agent-com-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-conversions-api-openapi.yml
- filename: serp-agent-com-plans-api-openapi.yml
  format: yaml
  label: SERP Agent Plans API
  slug: serp-agent-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-plans-api-openapi.yml
- filename: serp-agent-com-projects-api-openapi.yml
  format: yaml
  label: SERP Agent Projects API
  slug: serp-agent-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-projects-api-openapi.yml
- filename: serp-agent-com-webhooks-api-openapi.yml
  format: yaml
  label: SERP Agent Webhooks API
  slug: serp-agent-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-webhooks-api-openapi.yml
auth_types: []
description: Authentication is performed using an API key sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SERP Agent Authentication
name_suffix: Authentication
oauth_flows: []
overview: SERP Agent declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SERP Agent
provider_slug: serp-agent-com
scheme_count: 1
schemes:
- evidence: '-H "Authorization: Bearer $SERP_AGENT_API_KEY"'
  header: Authorization
  how_to_obtain: Obtain the API key (sk_…) from the signup response or by creating a new API key via the /v1/api-keys endpoint.
  location: header
  name: Bearer
  type: http-bearer
slug: serp-agent-com-authentication
source_filename: serp-agent-com-authentication.yml
source_heading: Authentication Profile
source_url: https://serp-agent.com/docs/agents
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://serp-agent.com/docs/agents\nsources:\n- https://serp-agent.com/docs/agents\n- https://serp-agent.com/docs/api\ndescription: Authentication is performed using an API key sent as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: '-H \"Authorization: Bearer $SERP_AGENT_API_KEY\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain the API key (sk_…) from the signup response or by creating a new API key via the /v1/api-keys endpoint.\nnote: No other authentication schemes (apiKey, oauth2, etc.) are documented.\ndocs: https://serp-agent.com/docs/agents\n"
source_yaml_url: https://artifacts.apis.io/serp-agent-com/authentication/serp-agent-com-authentication.yml
summary_line: 1 scheme
tags:
- SEO
- Automation
- Marketing
- Artificial Intelligence
- Software-as-a-Service
---
