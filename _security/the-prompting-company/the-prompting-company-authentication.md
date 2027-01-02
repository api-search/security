---
anonymous_access: false
api_key_in: []
api_specs:
- filename: the-prompting-company-account-api-openapi.yml
  format: yaml
  label: The Prompting Company Account API
  slug: the-prompting-company-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-account-api-openapi.yml
- filename: the-prompting-company-apps-publishing-api-openapi.yml
  format: yaml
  label: The Prompting Company Apps & Publishing API
  slug: the-prompting-company-apps-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-apps-publishing-api-openapi.yml
- filename: the-prompting-company-content-api-openapi.yml
  format: yaml
  label: The Prompting Company Content API
  slug: the-prompting-company-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-content-api-openapi.yml
- filename: the-prompting-company-knowledge-api-openapi.yml
  format: yaml
  label: The Prompting Company Knowledge API
  slug: the-prompting-company-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-knowledge-api-openapi.yml
- filename: the-prompting-company-personal-agents-api-openapi.yml
  format: yaml
  label: The Prompting Company Personal agents API
  slug: the-prompting-company-personal-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-personal-agents-api-openapi.yml
- filename: the-prompting-company-personas-api-openapi.yml
  format: yaml
  label: The Prompting Company Personas API
  slug: the-prompting-company-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-personas-api-openapi.yml
- filename: the-prompting-company-products-api-openapi.yml
  format: yaml
  label: The Prompting Company Products API
  slug: the-prompting-company-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-products-api-openapi.yml
- filename: the-prompting-company-prompts-api-openapi.yml
  format: yaml
  label: The Prompting Company Prompts API
  slug: the-prompting-company-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-prompts-api-openapi.yml
- filename: the-prompting-company-service-status-api-openapi.yml
  format: yaml
  label: The Prompting Company Service Status API
  slug: the-prompting-company-service-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-service-status-api-openapi.yml
- filename: the-prompting-company-simulations-api-openapi.yml
  format: yaml
  label: The Prompting Company Simulations API
  slug: the-prompting-company-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-simulations-api-openapi.yml
- filename: the-prompting-company-traffic-sources-api-openapi.yml
  format: yaml
  label: The Prompting Company Traffic & Sources API
  slug: the-prompting-company-traffic-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-traffic-sources-api-openapi.yml
- filename: the-prompting-company-visibility-mentions-api-openapi.yml
  format: yaml
  label: The Prompting Company Visibility & Mentions API
  slug: the-prompting-company-visibility-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-visibility-mentions-api-openapi.yml
auth_types: []
description: Authentication methods for The Prompting Company API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: The Prompting Company Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Prompting Company declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: The Prompting Company
provider_slug: the-prompting-company
scheme_count: 3
schemes:
- evidence: API keys are the recommended credential for integrations.
  header: x-api-key
  how_to_obtain: Create an organization API key from https://app.promptingco.com/{orgSlug}/settings/api-keys
  location: header
  name: API key
  type: apiKey
- evidence: 'After login, the CLI stores a local token and sends it as a bearer credential:'
  header: Authorization
  how_to_obtain: Run `tpc auth login` to perform a browser device flow and obtain a token stored locally.
  location: header
  name: OAuth bearer token
  type: http-bearer
- evidence: The browser sends the `better-auth.session_token` cookie automatically.
  header: better-auth.session_token
  how_to_obtain: Sign in via the dashboard; the session cookie is set in the browser.
  location: cookie
  name: Session cookie
  type: other
slug: the-prompting-company-authentication
source_filename: the-prompting-company-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.promptingcompany.com/cli/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.promptingcompany.com/cli/authentication.md\nsources:\n- https://docs.promptingcompany.com/cli/authentication.md\n- https://docs.promptingcompany.com/api/authentication.md\n- https://docs.promptingcompany.com/guides/quickstart-guide.md\n- https://docs.promptingcompany.com/api/quickstart.md\ndescription: Authentication methods for The Prompting Company API\nschemes:\n- type: apiKey\n  name: API key\n  evidence: API keys are the recommended credential for integrations.\n  location: header\n  header: x-api-key\n  how_to_obtain: Create an organization API key from https://app.promptingco.com/{orgSlug}/settings/api-keys\n- type: http-bearer\n  name: OAuth bearer token\n  evidence: 'After login, the CLI stores a local token and sends it as a bearer credential:'\n  location: header\n  header: Authorization\n  how_to_obtain: Run `tpc auth login` to perform a browser device flow\
  \ and obtain a token stored locally.\n- type: other\n  name: Session cookie\n  evidence: The browser sends the `better-auth.session_token` cookie automatically.\n  location: cookie\n  header: better-auth.session_token\n  how_to_obtain: Sign in via the dashboard; the session cookie is set in the browser.\ndocs: https://docs.promptingcompany.com/cli/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/the-prompting-company/authentication/the-prompting-company-authentication.yml
summary_line: 3 schemes
tags:
- AI Search
- Coding Agents
- Personal Agents
- Agent Experience
- Infrastructure
- Generative Engine Optimization
- AI Visibility
- Content
- Analytics
- MCP
---
