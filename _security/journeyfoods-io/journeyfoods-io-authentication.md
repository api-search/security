---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: journeyfoods-io-admin-api-openapi.yml
  format: yaml
  label: Journey Foods Admin API
  slug: journeyfoods-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-admin-api-openapi.yml
- filename: journeyfoods-io-allergens-api-openapi.yml
  format: yaml
  label: Journey Foods Allergens API
  slug: journeyfoods-io-allergens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-allergens-api-openapi.yml
- filename: journeyfoods-io-authentication-api-openapi.yml
  format: yaml
  label: Journey Foods Authentication API
  slug: journeyfoods-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-authentication-api-openapi.yml
- filename: journeyfoods-io-default-api-openapi.yml
  format: yaml
  label: Journey Foods Default API
  slug: journeyfoods-io-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-default-api-openapi.yml
- filename: journeyfoods-io-developer-api-openapi.yml
  format: yaml
  label: Journey Foods Developer API
  slug: journeyfoods-io-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-developer-api-openapi.yml
- filename: journeyfoods-io-developer-management-api-openapi.yml
  format: yaml
  label: Journey Foods Developer Management API
  slug: journeyfoods-io-developer-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-developer-management-api-openapi.yml
- filename: journeyfoods-io-formulation-api-openapi.yml
  format: yaml
  label: Journey Foods Formulation API
  slug: journeyfoods-io-formulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-formulation-api-openapi.yml
- filename: journeyfoods-io-ingredients-api-openapi.yml
  format: yaml
  label: Journey Foods Ingredients API
  slug: journeyfoods-io-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-ingredients-api-openapi.yml
- filename: journeyfoods-io-nutrients-api-openapi.yml
  format: yaml
  label: Journey Foods Nutrients API
  slug: journeyfoods-io-nutrients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-nutrients-api-openapi.yml
- filename: journeyfoods-io-products-api-openapi.yml
  format: yaml
  label: Journey Foods Products API
  slug: journeyfoods-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-products-api-openapi.yml
- filename: journeyfoods-io-public-services-api-openapi.yml
  format: yaml
  label: Journey Foods Public Services API
  slug: journeyfoods-io-public-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-public-services-api-openapi.yml
- filename: journeyfoods-io-users-api-openapi.yml
  format: yaml
  label: Journey Foods Users API
  slug: journeyfoods-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyfoods-io/openapi/journeyfoods-io-users-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Journey Foods Authentication
name_suffix: Authentication
oauth_flows: []
overview: Journey Foods secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Journey Foods
provider_slug: journeyfoods-io
scheme_count: 2
schemes:
- description: All API requests require an x-api-key header containing your active API key. Do not include 'Bearer' or 'Token' prefixes, simply pass the raw key in the x-api-key header.
  env_var: JOURNEYFOODS_API_KEY
  in: header
  key_management: You can generate and manage your API keys from your account settings.
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/journeyfoods-io-openapi.yml
  - https://dev.journeyfoods.io/dashboard/authentication
  type: apiKey
- description: 'Firebase ID token. Format: Bearer <token>'
  in: header
  name: Bearer
  note: Declared only in the developer-portal backend Swagger 2.0 document (dashboard/billing/admin routes); the public developer docs do not document it.
  parameter: Authorization
  sources:
  - openapi/journeyfoods-io-developer-portal-backend-swagger.yml
  type: apiKey
slug: journeyfoods-io-authentication
source_filename: journeyfoods-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://dev.journeyfoods.io/dashboard/authentication\ndocs: https://dev.journeyfoods.io/dashboard/authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  documented_primary: x-api-key header carrying a developer API key\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: \"All API requests require an x-api-key header containing your active API key. Do not include 'Bearer' or 'Token' prefixes, simply pass the raw key in the x-api-key header.\"\n  key_management: \"You can generate and manage your API keys from your account settings.\"\n  env_var: JOURNEYFOODS_API_KEY\n  sources:\n  - openapi/journeyfoods-io-openapi.yml\n  - https://dev.journeyfoods.io/dashboard/authentication\n- name: Bearer\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Firebase ID token. Format: Bearer <token>'\n  note: Declared only in the developer-portal backend\
  \ Swagger 2.0 document (dashboard/billing/admin routes); the public developer docs do not document it.\n  sources:\n  - openapi/journeyfoods-io-developer-portal-backend-swagger.yml\nplan_based_access:\n  note: \"Your API key's capabilities depend on your account's subscription plan. Certain endpoints or data fields may return 403 Forbidden if they are not included in your tier.\"\n  tiers:\n  - {plan: Basic, access: Core ingredient and nutrient data}\n  - {plan: Pro, access: Extended fields, allergen details, product data}\n  - {plan: Custom, access: Full access, custom integrations, dedicated support}\nresponse_codes:\n- {status: 200, description: Authentication successful. Request processed.}\n- {status: 401, description: Invalid, missing, or revoked API key.}\n- {status: 429, description: Rate limit exceeded for the provided API key.}\nbest_practices:\n- Rotate your keys periodically (e.g., every 90 days).\n- Use separate keys for development, staging, and production environments.\n\
  other_surfaces:\n- surface: MCP server https://mcp.journeyfoods.io/mcp\n  auth: \"Sign in with OAuth 2.0 and your Journey account. OAuth is live, including dynamic client registration and PKCE. Developer clients can send a key in the x-api-key header instead.\"\n  source: https://www.journeyfoods.io/mcp\n- surface: Help center description of the API\n  note: \"docs.journeyfoods.io/docs/integrations/api-access says 'Send your token as a Bearer header with each request', which conflicts with the developer portal's x-api-key instruction.\"\n  source: https://docs.journeyfoods.io/docs/integrations/api-access\n"
source_yaml_url: https://artifacts.apis.io/journeyfoods-io/authentication/journeyfoods-io-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Food
- Consumer Packaged Goods
- Supply Chain
- Ingredients
- Nutrition
- Artificial Intelligence
---
