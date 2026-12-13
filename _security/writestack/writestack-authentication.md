---
anonymous_access: false
api_key_in: []
api_specs:
- filename: writestack-access-groups-api-openapi.yml
  format: yaml
  label: WriteStack Access Groups API
  slug: writestack-access-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-access-groups-api-openapi.yml
- filename: writestack-api-keys-api-openapi.yml
  format: yaml
  label: WriteStack API Keys API
  slug: writestack-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-api-keys-api-openapi.yml
- filename: writestack-billing-api-openapi.yml
  format: yaml
  label: WriteStack Billing API
  slug: writestack-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-billing-api-openapi.yml
- filename: writestack-deployments-api-openapi.yml
  format: yaml
  label: WriteStack Deployments API
  slug: writestack-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-deployments-api-openapi.yml
- filename: writestack-domains-api-openapi.yml
  format: yaml
  label: WriteStack Domains API
  slug: writestack-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-domains-api-openapi.yml
- filename: writestack-observability-api-openapi.yml
  format: yaml
  label: WriteStack Observability API
  slug: writestack-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-observability-api-openapi.yml
- filename: writestack-projects-api-openapi.yml
  format: yaml
  label: WriteStack Projects API
  slug: writestack-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-projects-api-openapi.yml
- filename: writestack-registrar-api-openapi.yml
  format: yaml
  label: WriteStack Registrar API
  slug: writestack-registrar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-registrar-api-openapi.yml
- filename: writestack-speed-insights-api-openapi.yml
  format: yaml
  label: WriteStack Speed Insights API
  slug: writestack-speed-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-speed-insights-api-openapi.yml
- filename: writestack-user-api-openapi.yml
  format: yaml
  label: WriteStack User API
  slug: writestack-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-user-api-openapi.yml
- filename: writestack-web-api-openapi.yml
  format: yaml
  label: WriteStack Web API
  slug: writestack-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-web-api-openapi.yml
- filename: writestack-webhooks-api-openapi.yml
  format: yaml
  label: WriteStack Webhooks API
  slug: writestack-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-webhooks-api-openapi.yml
auth_types: []
description: Vercel authenticates API and CLI requests using personal access tokens.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: WriteStack Authentication
name_suffix: Authentication
oauth_flows: []
overview: WriteStack declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: WriteStack
provider_slug: writestack
scheme_count: 1
schemes:
- evidence: Pass the token as a Bearer token in the `Authorization` header of your request.
  header: Authorization
  how_to_obtain: Create a token in the Vercel dashboard under Account Tokens, or via the REST API or Vercel CLI (`vercel tokens create`).
  location: header
  name: Vercel Access Token
  type: http-bearer
slug: writestack-authentication
source_filename: writestack-authentication.yml
source_heading: Authentication Profile
source_url: https://vercel.com/docs/accounts/access-tokens.md#use-a-scoped-token-with-the-api
source_yaml: "generated: '2026-10-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vercel.com/docs/accounts/access-tokens.md#use-a-scoped-token-with-the-api\nsources:\n- https://vercel.com/docs/accounts/access-tokens.md#use-a-scoped-token-with-the-api\n- https://vercel.com/docs/cli/tokens.md\n- https://vercel.com/docs/getting-started-with-vercel.md?from=llms-txt\ndescription: Vercel authenticates API and CLI requests using personal access tokens.\nschemes:\n- type: http-bearer\n  name: Vercel Access Token\n  evidence: Pass the token as a Bearer token in the `Authorization` header of your request.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a token in the Vercel dashboard under Account Tokens, or via the REST API or Vercel CLI (`vercel tokens create`).\ndocs: https://vercel.com/docs/accounts/access-tokens.md#use-a-scoped-token-with-the-api\n"
source_yaml_url: https://artifacts.apis.io/writestack/authentication/writestack-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Substack
- Growth
- Analytics
- Content Creation
---
