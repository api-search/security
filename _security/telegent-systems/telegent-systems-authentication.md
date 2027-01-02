---
anonymous_access: false
api_key_in: []
api_specs:
- filename: telegent-systems-accounts-api-openapi.yml
  format: yaml
  label: Telegent Systems Accounts API
  slug: telegent-systems-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-accounts-api-openapi.yml
- filename: telegent-systems-distributors-api-openapi.yml
  format: yaml
  label: Telegent Systems Distributors API
  slug: telegent-systems-distributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-distributors-api-openapi.yml
- filename: telegent-systems-healthstatus-api-openapi.yml
  format: yaml
  label: Telegent Systems Health Status API
  slug: telegent-systems-healthstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-healthstatus-api-openapi.yml
- filename: telegent-systems-message-api-openapi.yml
  format: yaml
  label: Telegent Systems Message API
  slug: telegent-systems-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-message-api-openapi.yml
- filename: telegent-systems-numbers-api-openapi.yml
  format: yaml
  label: Telegent Systems Numbers API
  slug: telegent-systems-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-numbers-api-openapi.yml
- filename: telegent-systems-oauth2-api-openapi.yml
  format: yaml
  label: Telegent Systems O Auth2 API
  slug: telegent-systems-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-oauth2-api-openapi.yml
- filename: telegent-systems-packages-api-openapi.yml
  format: yaml
  label: Telegent Systems Packages API
  slug: telegent-systems-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-packages-api-openapi.yml
- filename: telegent-systems-products-api-openapi.yml
  format: yaml
  label: Telegent Systems Products API
  slug: telegent-systems-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-products-api-openapi.yml
- filename: telegent-systems-services-api-openapi.yml
  format: yaml
  label: Telegent Systems Services API
  slug: telegent-systems-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-services-api-openapi.yml
- filename: telegent-systems-sims-api-openapi.yml
  format: yaml
  label: Telegent Systems Sims API
  slug: telegent-systems-sims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-sims-api-openapi.yml
- filename: telegent-systems-sip-api-openapi.yml
  format: yaml
  label: Telegent Systems Sip API
  slug: telegent-systems-sip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-sip-api-openapi.yml
- filename: telegent-systems-subscribers-api-openapi.yml
  format: yaml
  label: Telegent Systems Subscribers API
  slug: telegent-systems-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-subscribers-api-openapi.yml
- filename: telegent-systems-subscriptions-api-openapi.yml
  format: yaml
  label: Telegent Systems Subscriptions API
  slug: telegent-systems-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-subscriptions-api-openapi.yml
- filename: telegent-systems-voice-api-openapi.yml
  format: yaml
  label: Telegent Systems Voice API
  slug: telegent-systems-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-voice-api-openapi.yml
- filename: telegent-systems-webhooks-api-openapi.yml
  format: yaml
  label: Telegent Systems Webhooks API
  slug: telegent-systems-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-webhooks-api-openapi.yml
- filename: telegent-systems-work-groups-api-openapi.yml
  format: yaml
  label: Telegent Systems Work Groups API
  slug: telegent-systems-work-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-work-groups-api-openapi.yml
auth_types: []
description: Authentication methods for Telegent APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Telegent Systems Authentication
name_suffix: Authentication
oauth_flows: []
overview: Telegent Systems declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Telegent Systems
provider_slug: telegent-systems
scheme_count: 2
schemes:
- evidence: Partner generated first OAuth token successfully against `/v1.0/oauth2/tokens`.
  flows:
  - client_credentials
  how_to_obtain: Obtain `AccountKey` and `AccountSecret` from Telegent (issued via secure channel). Use them in a POST request to `/v1.0/oauth2/tokens` (optionally include `ApiEndpoint`).
  name: OAuth2
  token_url: POST /v1.0/oauth2/tokens
  type: oauth2
- evidence: Your Telegent distributor API key, sent in the `Authorization` header (the `Bearer ` prefix is optional).
  header: Authorization
  how_to_obtain: Receive a distributor API key from Telegent (issued to the partner). Include it in the `Authorization` header as a Bearer token.
  location: header
  name: distributorKey
  type: http-bearer
slug: telegent-systems-authentication
source_filename: telegent-systems-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.telegent.com/onboarding/phase-1.md
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.telegent.com/onboarding/phase-1.md\nsources:\n- https://docs.telegent.com/onboarding/phase-1.md\n- https://docs.telegent.com/api-reference/mpaas-core/oauth2/generate-api-token.md\n- https://docs.telegent.com/api-reference/sip-control-plane/sip-credentials/list-sip-credentials.md\n- https://docs.telegent.com/api-reference/sip-control-plane/sip-credentials/create-a-sip-credential.md\ndescription: Authentication methods for Telegent APIs\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: Partner generated first OAuth token successfully against `/v1.0/oauth2/tokens`.\n  flows:\n  - client_credentials\n  token_url: POST /v1.0/oauth2/tokens\n  how_to_obtain: Obtain `AccountKey` and `AccountSecret` from Telegent (issued via secure channel). Use them in a POST request to `/v1.0/oauth2/tokens`\n    (optionally include `ApiEndpoint`).\n- type: http-bearer\n  name: distributorKey\n\
  \  evidence: Your Telegent distributor API key, sent in the `Authorization` header (the `Bearer ` prefix is optional).\n  location: header\n  header: Authorization\n  how_to_obtain: Receive a distributor API key from Telegent (issued to the partner). Include it in the `Authorization` header as a Bearer token.\ndocs: https://docs.telegent.com/onboarding/phase-1.md\n"
source_yaml_url: https://artifacts.apis.io/telegent-systems/authentication/telegent-systems-authentication.yml
summary_line: 2 schemes
tags:
- Mobile Network
- AI Agents
- MVNO
- Messaging
- Voice
- mPaaS
- Unified Communications
---
