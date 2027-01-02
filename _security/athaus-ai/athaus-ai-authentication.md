---
anonymous_access: true
api_key_in: []
api_specs:
- filename: athaus-ai-public-api-openapi.yml
  format: yaml
  label: Athaus Public API
  slug: athaus-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-public-api-openapi.yml
- filename: athaus-ai-api-keys-api-openapi.yml
  format: yaml
  label: Athaus API Keys API
  slug: athaus-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-api-keys-api-openapi.yml
- filename: athaus-ai-automations-api-openapi.yml
  format: yaml
  label: Athaus Automations API
  slug: athaus-ai-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-automations-api-openapi.yml
- filename: athaus-ai-contacts-api-openapi.yml
  format: yaml
  label: Athaus Contacts API
  slug: athaus-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-contacts-api-openapi.yml
- filename: athaus-ai-events-api-openapi.yml
  format: yaml
  label: Athaus Events API
  slug: athaus-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-events-api-openapi.yml
- filename: athaus-ai-files-api-openapi.yml
  format: yaml
  label: Athaus Files API
  slug: athaus-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-files-api-openapi.yml
- filename: athaus-ai-inquiries-api-openapi.yml
  format: yaml
  label: Athaus Inquiries API
  slug: athaus-ai-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-inquiries-api-openapi.yml
- filename: athaus-ai-listings-api-openapi.yml
  format: yaml
  label: Athaus Listings API
  slug: athaus-ai-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-listings-api-openapi.yml
- filename: athaus-ai-me-api-openapi.yml
  format: yaml
  label: Athaus Me API
  slug: athaus-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-me-api-openapi.yml
- filename: athaus-ai-projects-api-openapi.yml
  format: yaml
  label: Athaus Projects API
  slug: athaus-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-projects-api-openapi.yml
- filename: athaus-ai-proposals-api-openapi.yml
  format: yaml
  label: Athaus Proposals API
  slug: athaus-ai-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-proposals-api-openapi.yml
- filename: athaus-ai-test-mode-api-openapi.yml
  format: yaml
  label: Athaus Test mode API
  slug: athaus-ai-test-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-test-mode-api-openapi.yml
- filename: athaus-ai-viewings-api-openapi.yml
  format: yaml
  label: Athaus Viewings API
  slug: athaus-ai-viewings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-viewings-api-openapi.yml
- filename: athaus-ai-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Athaus Webhook Endpoints API
  slug: athaus-ai-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-webhook-endpoints-api-openapi.yml
- filename: athaus-ai-webhooks-api-openapi.yml
  format: yaml
  label: Athaus Webhooks API
  slug: athaus-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Athaus Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Athaus secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Athaus
provider_slug: athaus-ai
scheme_count: 3
schemes:
- bearerFormat: API key (ath_live_... or ath_test_...)
  description: An API key created in the settings of Athaus. A live key (ath_live_...) acts for the office it belongs to; a test key (ath_test_...) acts in that office's test office, where nothing leaves Athaus. A session cookie does not work at /v1.
  header: 'Authorization: Bearer ath_live_...'
  key_prefixes:
  - ath_live_
  - ath_test_
  - ath_
  name: BearerAuth
  notes:
  - '/v1 knows exactly one way to sign in: an API key in the Authorization header. No cookie, no parameter in the address, no CORS.'
  - Keys are created in the app (Settings, API keys), shown only once, and stored only as a hash; keys exist in the Lior Scale plan and older Pro contracts, otherwise 403 plan_required.
  - More than 20 invented keys from one address within a minute gets 429.
  scheme: bearer
  sources:
  - openapi/athaus-ai-openapi.yml
  type: http
- description: 'Sign-in of a person at the search MCP server https://mcp.athaus.ai/mcp, which asks for exactly these scopes. No operation of this document needs it: the catalog is open and /v1 takes an API key.'
  flows:
  - authorizationUrl: https://www.athaus.ai/api/auth/oauth2/authorize
    flow: authorizationCode
    scopes: 3
    tokenUrl: https://www.athaus.ai/api/auth/oauth2/token
  name: OAuth2
  notes:
  - OAuth 2.1 with consent; there is no key for the MCP server.
  protected_resource_metadata: https://mcp.athaus.ai/.well-known/oauth-protected-resource/mcp
  sources:
  - openapi/athaus-ai-openapi.yml
  type: oauth2
- description: GET /api/public/properties, GET /api/public/properties/{id} and the land value baseline need no sign-in and no key.
  name: Anonymous catalog
  sources:
  - openapi/athaus-ai-openapi.yml
  type: none
slug: athaus-ai-authentication
source_filename: athaus-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/athaus-ai-openapi.yml; https://docs.athaus.ai/api/v1/anmeldung.md; https://docs.athaus.ai/mcp/werkzeuge/suche.md\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API key (ath_live_... or ath_test_...)\n  description: An API key created in the settings of Athaus. A live key (ath_live_...) acts for the office it belongs to; a test key (ath_test_...) acts in that office's test office, where nothing leaves\n    Athaus. A session cookie does not work at /v1.\n  sources:\n  - openapi/athaus-ai-openapi.yml\n  header: 'Authorization: Bearer ath_live_...'\n  key_prefixes:\n  - ath_live_\n  - ath_test_\n  - ath_\n  notes:\n  - '/v1 knows exactly one way to sign in: an API key in the Authorization header. No cookie, no parameter in the address, no CORS.'\n  - Keys are created in the app (Settings, API keys), shown only\
  \ once, and stored only as a hash; keys exist in the Lior Scale plan and older Pro contracts, otherwise 403 plan_required.\n  - More than 20 invented keys from one address within a minute gets 429.\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.athaus.ai/api/auth/oauth2/authorize\n    tokenUrl: https://www.athaus.ai/api/auth/oauth2/token\n    scopes: 3\n  description: 'Sign-in of a person at the search MCP server https://mcp.athaus.ai/mcp, which asks for exactly these scopes. No operation of this document needs it: the catalog is open and /v1 takes an\n    API key.'\n  sources:\n  - openapi/athaus-ai-openapi.yml\n  protected_resource_metadata: https://mcp.athaus.ai/.well-known/oauth-protected-resource/mcp\n  notes:\n  - OAuth 2.1 with consent; there is no key for the MCP server.\n- name: Anonymous catalog\n  type: none\n  description: GET /api/public/properties, GET /api/public/properties/{id} and the land value baseline need no\
  \ sign-in and no key.\n  sources:\n  - openapi/athaus-ai-openapi.yml\ndocs: https://docs.athaus.ai/api/v1/anmeldung\n"
source_yaml_url: https://artifacts.apis.io/athaus-ai/authentication/athaus-ai-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Real Estate
- Property Search
- Germany
- MCP
- AI Agents
- Listings
- Webhook
- Company
---
