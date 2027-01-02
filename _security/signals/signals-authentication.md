---
anonymous_access: false
api_key_in: []
api_specs:
- filename: signals-analytics-api-openapi.yml
  format: yaml
  label: Signals Analytics API
  slug: signals-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-analytics-api-openapi.yml
- filename: signals-campaigns-api-openapi.yml
  format: yaml
  label: Signals Campaigns API
  slug: signals-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-campaigns-api-openapi.yml
- filename: signals-catalog-api-openapi.yml
  format: yaml
  label: Signals Catalog API
  slug: signals-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-catalog-api-openapi.yml
- filename: signals-connections-api-openapi.yml
  format: yaml
  label: Signals Connections API
  slug: signals-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-connections-api-openapi.yml
- filename: signals-conversations-api-openapi.yml
  format: yaml
  label: Signals Conversations API
  slug: signals-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-conversations-api-openapi.yml
- filename: signals-customers-api-openapi.yml
  format: yaml
  label: Signals Customers API
  slug: signals-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-customers-api-openapi.yml
- filename: signals-orders-api-openapi.yml
  format: yaml
  label: Signals Orders API
  slug: signals-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-orders-api-openapi.yml
- filename: signals-organization-and-agent-settings-api-openapi.yml
  format: yaml
  label: Signals Organization and agent settings API
  slug: signals-organization-and-agent-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-organization-and-agent-settings-api-openapi.yml
- filename: signals-phone-lines-api-openapi.yml
  format: yaml
  label: Signals Phone lines API
  slug: signals-phone-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-phone-lines-api-openapi.yml
- filename: signals-returns-api-openapi.yml
  format: yaml
  label: Signals Returns API
  slug: signals-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-returns-api-openapi.yml
- filename: signals-settings-api-openapi.yml
  format: yaml
  label: Signals Settings API
  slug: signals-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-settings-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Signals Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Signals secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Signals
provider_slug: signals
scheme_count: 1
schemes:
- description: Organization-bound merchant-admin consent. Authorization code with S256 PKCE; resource=https://api.returnsignals.com/public-api at authorization, exchange and refresh. This release permits read operations only.
  flows:
  - authorizationUrl: https://api.returnsignals.com/mcp/oauth/authorize
    flow: authorizationCode
    scopes: 7
    tokenUrl: https://api.returnsignals.com/mcp/oauth/token
  name: MerchantOAuth
  sources:
  - openapi/signals-openapi.yml
  type: oauth2
slug: signals-authentication
source_filename: signals-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/signals-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: MerchantOAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.returnsignals.com/mcp/oauth/authorize\n    tokenUrl: https://api.returnsignals.com/mcp/oauth/token\n    scopes: 7\n  description: Organization-bound merchant-admin consent. Authorization code with S256 PKCE;\n    resource=https://api.returnsignals.com/public-api at authorization, exchange and refresh.\n    This release permits read operations only.\n  sources:\n  - openapi/signals-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/signals/authentication/signals-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- E-Commerce
- Customer Experience
- Messaging
- Returns
- Conversational AI
- Analytics
- Shopify
---
